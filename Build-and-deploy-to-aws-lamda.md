

## Build and deploy to aws lamda

- **ONLY works in linux**, you could run local dev server in any os, but aws lamda is in linux x64, some dependencies need to be prebuilt and upload to lamda, so need the build process in linux x64, you could do it in ci or any linux server/destop env.

- Get a aws account, create aws_access_key_id and aws_secret_access_key, put it in `~/.aws/credentials`, like this:
```bash
[default]
aws_access_key_id = <your aws_access_key_id>
aws_secret_access_key = <your aws_secret_access_key>
```
refer to https://docs.aws.amazon.com/general/latest/gr/aws-security-credentials.html.


```bash
# create serverless.yml
cp lamda/serverless.sample.yml lamda/serverless.yml
```
edit `lamda/serverless.yml`, make sure you set proper name and required env
```yml
# you can define service wide environment variables here
  environment:
    NODE_ENV: production

    ## for google cloud api crendential path
    GOOGLE_APPLICATION_CREDENTIALS: your-google-credential-path

```

```bash
# then run this cmd to deploy to aws lamda, full build, may take more time
npm run deploy

## watch lamda server log
npm run watch

## update function
npm run update

## update without build, fast update, no rebuild
npm run u
```

### Extra deploy steps
To make it work in aws lamda, need extra setting in your lamda console

- Create api gateway for your lamda function, shape as `https://xxxx.execute-api.us-east-1.amazonaws.com/default/poc-your-bot-name-dev-bot/{action+}`
- Make sure your lamda function's timeout more than 3 minutes
- That is it.