Welcome to the juice-shop wiki!
GitHub offers a range of features designed to enhance and uphold the quality of your codebase. Some of these features, such as the dependency graph and Dependabot alerts, are accessible across all plans. On the other hand, certain advanced security functionalities necessitate a GitHub Advanced Security (GHAS) subscription, coupled with [CodeQL](https://codeql.github.com/). This tutorial will provide a systematic walkthrough on 'How to Setup/Enable Advanced Security using CodeQL in GitHub.'

GitHub presents two modes for Advanced Security implementation. For public repositories, a straightforward CodeQL setup can be activated with a single click. However, for an advanced CodeQL configuration, a deeper understanding of 'GitHub Actions' is required. Furthermore, access to 'Runners' is imperative to execute a customized CodeQL setup.

This guide will comprehensively cover both configurations, offering a step-by-step approach to facilitate the setup process. I have used famous [juice-shop](https://github.com/juice-shop/juice-shop) public repo ([MIT License](https://github.com/juice-shop/juice-shop/blob/master/LICENSE)) and modified it to include Java and Visual Studio code. 

# Task 1: Create a Fork 

* Open your browser and navigate to [https://github.com/zjaveed/CodeQL-Setup](https://github.com/zjaveed/CodeQL-Setup)  
Make a [fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) by clicking on `Fork`. 

<img width="800" alt="image" src="https://github.com/zjaveed/CodeQL-Setup/assets/6940132/0d0c9502-182c-420b-851f-fd2f47e643b4">

* Make sure to choose your account and provide a name if `CodeQL-Setup` not available.

<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/282f58f7-d38f-46f9-9753-9368ca6abe26">


# Task 2: Enable Advance Security

* Once you have forked the repository, now you have the complete control of this repository. Click on `Settings` and then `Code security and analysis`. Here you can see all settings regarding security. 
* Make sure that you have enabled all the Settings. I would also recommend to enable [Dependabot](https://github.com/dependabot), an automated dependency updates built into GitHub. 

<img width="800" alt="image" src="https://github.com/zjaveed/CodeQL-Setup/assets/6940132/de0634ea-1751-4fa4-8c4f-36c638eed577">


# Task 3: CodeQL Default Setup 

* To enable CodeQL Default Setup, simply under Code Scanning, click on setup and select `Default Setup`. It will automatically detect the your repository language and will prompt you for default setup. 

<img width="800" alt="image" src="https://github.com/zjaveed/CodeQL-Setup/assets/6940132/81c28ffb-14e5-4110-a02e-3b588ff487ad">

* In our case it has detected `JavaScript / TypeScript`, `Python` and `Java / Kotlin`. Please confirm `Enable CodeQL` to enable default setup. As Java is a compiled language, it will try automatically to find the build file from the repository. 

<img width="480" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/10967a26-a26f-4c7b-93a0-81f38e774e3e">

* Wait for few minutes and then Navigate to `Security` Tab and then click on `Code scanning`. Here we can see warnings along with their severity level. 

<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/1f479270-6755-4505-ada9-8549333d2b8a">


* Also click on `Tool status` to observe if tool configuration is throwing any warning or error. If we have to disable default setup, then we have to do it in `Settings` and in `Tool Status` remove tools configuration files. 

<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/d344d9a7-f1d1-4fc3-89b1-346da7ccba0a">


# Task 4: CodeQL Advanced Setup

* Code Scannings using Advanced Setup requires that repository has [Actions](https://docs.github.com/en/actions) enabled. 
<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/b4829b02-de21-48a5-a9e3-1c04e2595855">

* If your repository doesn't have access to [GitHub-hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners) (paid plan for private repositories) then you have to create [self-hosted](https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners) Runners. For this demo we recommend to create three 'self-hosted' Runners. 
 
<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/0bed9e33-9c76-4ecb-b27b-3016fd2e7a7a">



## Initial Setup 

* In `Code security and analysis` under Code scanning, select `Set up` and click on `Advanced` (If you successfully removed Default Setup already). GitHub advanced AI system will prepare a best suited `Codeql.yml`  file content. Please replace the content of the file with the following. 
Alternatively you can also select, `switch to advanced`.




***

    name: "CodeQL"
    
    on:
      push:
        branches: [ "main" ]
      pull_request:
        branches: [ "main" ]
      
    jobs:
      analyze:
        name: Analyze
        runs-on: self-hosted
    
        strategy:
          fail-fast: false
      
        steps:
        - name: Checkout repository
          uses: actions/checkout@v4
    
        # setup nodejs
        - name: Setup Node for Python or JS Only
          uses: actions/setup-node@v4
          with:
            node-version: 18
        
        # Initializes the CodeQL tools for scanning.
        - name: Initialize CodeQL
          uses: github/codeql-action/init@v3
          with:
            languages: javascript-typescript
           
    
        # Perform analysis and upload result back to GitHub
        - name: Perform CodeQL Analysis
          uses: github/codeql-action/analyze@v3
          with:
            category: "javascript-typescript"
***


## Ignore Directories or Certain Files

    # Initializes the CodeQL tools for scanning.
    - name: Initialize CodeQL
      uses: github/codeql-action/init@v3
      with:
        languages: javascript-typescript
        config: |
            paths-ignore:
              - /data/static/codefixes/*.ts


## Matrix Language

A [Matrix Strategy](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs) lets you use variables in a single job definition to automatically create multiple job runs that are based on the combinations of the variables. For example, you can use a matrix strategy to test your code in multiple versions of a language or on multiple operating systems / languages. As our code has Javascript, Python and Java, so we can use the same action with help of matrix strategy.


      name: "Code Scanning using CodeQL"
      
      on:
        push:
          branches: [ "main" ]
        pull_request:
          branches: [ "main" ]
        
      jobs:
        analyze:
          name: Analyze
          runs-on: self-hosted
      
          strategy:
            fail-fast: false
            matrix:
              language: [ 'javascript', 'python' ]
        
          steps:
          - name: Code Language 
            run: echo ${{ matrix.language }}
          
          - name: Checkout repository
            uses: actions/checkout@v4
      
          # setup nodejs
          - name: Setup Node for Python or JS Only
            uses: actions/setup-node@v4
            with:
              node-version: 18
          
          # Initializes the CodeQL tools for scanning.
          # ignore some files
          - name: Initialize CodeQL
            uses: github/codeql-action/init@v3
            with:
              languages: ${{ matrix.language }}
              config: |
                  paths-ignore:
                    - /data/static/codefixes/*.ts
             
      
          # Perform analysis and upload result back to GitHub
          - name: Perform CodeQL Analysis
            uses: github/codeql-action/analyze@v3
            with:
              category: "/language:${{matrix.language}}"


* You will observe that now we have two jobs that ran against one 'Action'.

<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/ee426c44-28dd-43b8-9189-9aba0f909e86">

## Compiled Language and Conditional Flow

Nowadays, Enterprise solutions are programmed with compiled as well as with languages having an interpreter. GitHub Actions provides native support for compiled languages and we can customise our workflow to call build system for compilation as a tool chain process. In the following example, we will use `Java` as a compiled language and `maven` to build java project.

      name: "Code Scanning using CodeQL"
      on:
        push:
          branches: [ "main" ]
        pull_request:
          branches: [ "main" ]
        
      jobs:
        analyze:
          name: CodeQL Code Scanning
          runs-on: self-hosted
      
          strategy:
            fail-fast: false
            matrix:
              language: [ 'javascript', 'python', 'java' ]
                # CodeQL supports [ 'cpp', 'csharp', 'go', 'java', 'javascript', 'python', 'ruby', 'swift' ]
                # Use only 'java' to analyze code written in Java, Kotlin or both
                # Use only 'javascript' to analyze code written in JavaScript, TypeScript or both
                # Learn more about CodeQL language support at https://aka.ms/codeql-docs/language-support
          
          
          steps:
            - name: Code Language 
              run: echo ${{ matrix.language }}
              
            - name: Checkout Source
              uses: actions/checkout@v4
          
            - if: ${{ matrix.language == 'java' }}
              name: Set up JDK for Java Code
              uses: actions/setup-java@v3
              with:
                java-version: 11
                java-package: jdk
                distribution: microsoft
                # Using the integrated cache functionality to speed up builds
                cache: maven
            
            - if: ${{ matrix.language == 'python'  || matrix.language == 'javascript' }}
              name: Initialize CodeQL Scanning for Interpreter Languages
              uses: github/codeql-action/init@v2
              with:
                languages: ${{ matrix.language }}
                config: |
                  paths-ignore:
                    - /data/static/codefixes/*.ts
          
             
                
            - if: ${{ matrix.language == 'python'  || matrix.language == 'javascript' }}     
              name: Setup Node for Python or JS Only
              uses: actions/setup-node@v4
              with:
                node-version: 18
      
            - if: ${{ matrix.language == 'python'  || matrix.language == 'javascript' }} 
              name: Autobuild for Python or JS Only
              uses: github/codeql-action/autobuild@v2
              
            
            # We are using a custom build step to have greater control over the build process over using autobuild
            #- name: Custom Build Step
            - if: ${{ matrix.language == 'java' }}
              name: Initialize CodeQL Scanning for Java
              uses: github/codeql-action/init@v2
              with:
                languages: ${{ matrix.language }}
                #config-file: ./.github/codeql/codeql-config.yml
                queries: security-extended
                packs: +codeql/java-queries:experimental/Security/CWE/CWE-020/Log4jJndiInjection.ql
                
            - if: ${{ matrix.language == 'java' }}
              name: Custom Build Step for Compiled Langugage
              run: mvn compile -B
              shell: bash
      
            - name: Perform CodeQL Analysis
              uses: github/codeql-action/analyze@v2
              with:
                category: "/language:${{matrix.language}}"



* Please `commit` the file and see the results in `Actions`. 

<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/2d58f637-5792-4f1a-92b6-16291d61a48b">

## Scanning on Demand and on Schedule

* As a best practice, We can exclude some directories that will not be monitored for changes like `dependabot`. Also I recommend a routine build process as well as on-demand scan to avoid any vulnerability in the code. 
Please modify `CodeQl.yml` 

      name: "Code Scanning using CodeQL"
      
      on:
        push:
         branches:
            - '**'
            - '!dependabot/**'
        workflow_dispatch:
        pull_request:
          branches:
            - main
        schedule:
          - cron: "*/30 * * * *"


# Task 4: Ruleset

* A [GitHub Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) is a named list of rules that apply to a repository. You can create rulesets to control how people can interact with selected branches and tags in a repository. You can control things like who can push commits to a certain branch, or who can delete or rename a tag.
* For this task, lets create a ruleset, give it a meaningful name, enable it, apply on default branch and you can add admin as to 'by-pass' rule as well. 

<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/ede0edf4-fa16-4888-8da8-558cb1c9a696">


## Branch Protection Ruleset
* Enable, `require a pull request before merging` and `Required approvals` to 1. Also enable `Require status checks to pass`. Click on `Add checks`. If your workflow has successfully completed once, you can start typing 'Java' and a list will automatically fetch possible code-scanning checks from configuration file. Add  Code Scanning for `Java`, `Javascript` and for `Python`. click create and save. 

<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/0df371da-40db-42c0-ae90-6b779dca748b">


## Required Workflow and Enforce Security Checks
* Please checkout code on your local machine or use [GitHub Codespaces](https://github.com/features/codespaces) to instantly start modifying the code in a `branch`. We have already created a ready to use `Task` that will introduce a java vulnerability into the codebase (see screenshot). Commit and Push the code. 
* Alternatively you can apply patch,  patches.tgz file under patches/log4j-vulnerability 

`tar -xzvf ./patches/log4j-vulnerability/patches.tgz`


<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/6a92b13f-9f40-4704-b5ba-9d65cc3c33b8">


* Navigate back to your repository and create a pull request. As we have enabled required workflow in previous section so GitHub will automatically start building the workflow on pull request. 

<img width="800" alt="image" src="https://github.com/zjaveed/juice-shop/assets/6940132/e65e3ea1-438f-4d29-835c-556c2f32ff77">

As you can see we intentionally injected log4j vulnerability and codeQL scanning has intelligently identified it. You can further click on error to look further details of the vulnerability and how to fix it. 
If you believe its false-positive or you still want to merge the code with current vulnerability you can also dismiss the warning. 


During this exercise, we have learned
- How to enable GitHub Advance Security
- How to enable default setup 
- How to remove CodeQL configurations
- How to setup CodeQL advance set up
- How to enforce Required Workflow using GitHub Rulesets 
- Some best practices around Actions, Pull request etc. 
