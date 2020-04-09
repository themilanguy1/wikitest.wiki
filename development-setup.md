Development
====================================

# Server
Go to the project root directory.

## Setup / Run Server

```zsh
  npm install & npm start
```

### Test accounts
<table>
  <tr><th>login</th><th>password</th></tr>
  <tr><td>helpdesk@dockbite.nl</td><td>welkom</td></tr>
</table>

# Client
Go to the client directory. 

## Setup Client
Go to the client folder inside the root directory

```zsh
  npm install && bower install
```

## Config
build/js/config.js
```zsh
  angular.module("tic-rma").constant('config', {
    'host': 'http://localhost:3000',
    'backend': '/api', 
    'templateLocation': 'pages',
    'rmaBackend': true,
    'slaVisible': true,
    'termsAndConditions': 'www.aenc.nl/algemene-voorwaarden',
    'WL_DISPLAY_NAME': 'Epatra',
    'WL_LEGAL_NAME':'Epatra B.V.',
    'WL_EMAIL_INFO': 'info@epatra.nl'
  });
```

## Run Client
```zsh
  grunt
```
