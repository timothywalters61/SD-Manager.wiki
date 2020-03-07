I have created branches for everyone so that we can each work on our own branch without affecting anyone else's code. We can merge the code as we go along or towards the end so that everything ends up on the master branch.

# Prerequisites

You will need to have git set up on your computer.

* If you are on windows you can install it from here: https://git-scm.com/downloads
* If you are on ubuntu you can either install it from the same link or run the following command in the terminal:

`sudo apt install git`
## 1. Cloning the repository

**a)** The first thing you will need to do is to clone the repository onto your computer. You do this by opening the git bash (windows) or the terminal (ubuntu), changing directory to the one you want to store the repository in and running the following command (pick the one with your username)

***
### timothywalters61:
`git clone --single-branch --branch timothywalters61 https://github.com/timothywalters61/SD-Manager.git`
### JCR1999:
`git clone --single-branch --branch JCR1999 https://github.com/timothywalters61/SD-Manager.git`
### mikayla-anne:
`git clone --single-branch --branch mikayla-anne https://github.com/timothywalters61/SD-Manager.git`
### szulu107:
`git clone --single-branch --branch szulu107 https://github.com/timothywalters61/SD-Manager.git`
### razeen-21:
`git clone --single-branch --branch razeen https://github.com/timothywalters61/SD-Manager.git`
### phediso99:
`git clone --single-branch --branch phediso99 https://github.com/timothywalters61/SD-Manager.git`

***

**b)** Now change directory into the folder that was created:

`cd SD-Manager`

**c)** If you now run the following command, you can check that you are in the correct branch:

`git branch`

You should see a star next to your branch name!

## 2. Pushing changes back into the repository

When you have made some changes, you can push the changes you have made back into the repository like so:

**a)** Open the git bash (windows) or terminal (ubuntu) in the root folder of the repository on your computer, i.e. COMS2014-Assignment-2019 and type the following command:

`git add .`

    > Note the .

You can then see what changes have been staged by typing in the following command:

`git status`

Once you are ready to commit the changes, use the following command:

`git commit -m "Insert a commit message here explaining what you changed."`

And finally, push to the repository:

`git push`

And that's it! You should be able to see your changes in the repository (make sure you choose your branch from the dropdown list on the top left!)


