//to merge changes from master

// first point to master branch and pull the changes to local disk

    git checkout master
    git pull

//now point to feature branch and apply changes from master (in the local folder)

    git checkout feature-yogeesh
    git merge master // use kdiff3 tool and avoid this line
    git commit -a -m "added comments" //commit changes to local git; avoided git add -A and git commit -m "comments"
    git push //push changes to web

//now go to web and create new pull request and leave it to lead

//leads to promote the changes to stable branch and QA to get build via Jenkins.

***
