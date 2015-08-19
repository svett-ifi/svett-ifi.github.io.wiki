## the `master` branch

  A mirror of the /public folder in the production branch. You should not have to touch this branch.

## the `staging` branch

  When an event is accepted for [staging](Event-workflow.md#Staging), it is merged to this branch.
  The branch from which the event was merged is not destroyed after this.

  Anyone can contribute to the `staging` branch. This is done with a PR.
  Important: cc author and committer of the files you change. They will have to
  pull in your changes into their branch. (I.e. with cherry picking or rebasing)

  This is the branch you build from locally to see everything that is soon ready to be published.

## the `production` branch

  Only when an event is accepted to [deployment](Event-workflow.md#Deploy), it is merged to production.
  A web hook will deploy changes in `production` to master, and thereby publish the new content.
