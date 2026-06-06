## Install the git software
* https://git-scm.com/install/

## Use the course repository
- The course repository is a template, which requires this specific workflow.

### Copy the course repository
Get a private copy of our repository (do not fork it).
* Click Use this template > Create new repository.
* Name it fhnw-phycom-YOUR_GITHUB_USER
* Set visibility to Private > Create repository.
* Use git to clone your private repository (not ours)
    ```
    $ git clone git@github.com:YOUR_GITHUB_USER/\
    fhnw-phycom-YOUR_GITHUB_USER.git
    ```

### Use your private repository
Work in private, add us as collaborators, to share.
* Open your repository directory in a terminal, e.g.
    ```
    $ cd fhnw-phycom-YOUR_GITHUB_USER
    ```
* Use git to add files, commit and push changes.
    ```
    $ git status $ git commit my.txt
    $ git add my.txt $ git push
    ```
* Settings > Collab… > Add People > @tamberg
* To share code with us, post links to MS Teams. 

### Update your repository
Update your private copy of our repository (weekly).
* Open your repository directory in a terminal, e.g.
    ```
    $ cd fhnw-phycom-YOUR_GITHUB_USER
    ```
* Use git to add upstream (once), fetch and merge.
    ```
    $ git remote add upstream git@github.com:\
    tamberg/fhnw-phycom.git && git remote -v
    $ git fetch upstream && git checkout main
    $ git merge upstream/main --allow-un<TAB>
    ```
