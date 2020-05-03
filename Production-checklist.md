## TODO for prod production deployment

1.  Get the current flow into CircleCI for deployment (dev and prod)
  * Deploying a theme update should trigger the deployment flow
2.  Get a prod DB stood up that we can use, with backups
3.  Figure out how to link from a challenge to the individual forum
  * Can be handled by the forums processor
  * We need to make sure that tasks *don't* create a forum
4.  Figure out all the necessary TC website links to the forums so they point to the new forum site
5.  Figure out SSO from the TC site down to the forums 
  * I have opened a discussion in Slack about this
6.  Fix up the theme and get confirmation that it looks OK from someone at Topcoder

## Things we need to discuss

* Are we handling the roles correctly in a way that makes sense?  I see this getting a little out of hand due to creating a new role for every challenge.  
  * Did we talk to Vanilla about a $ version that has groups available?
