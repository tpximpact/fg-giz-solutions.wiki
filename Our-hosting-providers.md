## Staging environment

we are using heroku to host our staging environment @ [https://giz-solutions.herokuapp.com/](https://giz-solutions.herokuapp.com/). Auto deployment has been setup on checking into master.

## Mittwalde hosting (production)

We are now hosting soluions.giz.de on [mittwald](https://www.mittwald.de/). The infrastructure is rolled out on centos/passenger/apache using chef recipes that are checked into our [chef-futuregov repository](https://github.com/wearefuturegov/chef-futuregov/wiki). 

Due to privacy concerns from the client we are not backing up the server remotely on rsync and so cooking the infrastructure from this [branch](https://github.com/wearefuturegov/chef-futuregov/pull/8). There were also some differences with our linode / memset servers around default firewalld settings. This led to some IP6 firewall issues during deployment. This branch also contains some changes to address this issue. 

Tp deploy to production use this capistrano command:

```bundle exec cap production deploy```

# Files

We are hosting the images saved against solutions on AWS (S3)