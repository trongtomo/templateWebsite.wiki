*  Go to [spotify dev dashboard](https://developer.spotify.com/dashboard/applications) and create new application
*  You can see your Client ID and Client serect
*  Go to this web site [generator access code for spotify](https://spotify-refresh-token-generator.netlify.app/#dashboard)
*  Input your client id and client serect with redirect ui( can be your domains or localhost...)
*  Hit Generate button it will redirect with your redirect ui above with `$CODE`
*  Now open your cmd and copy this `curl -d client_id=$CLIENT_ID -d client_secret=$CLIENT_SECRET -d grant_type=authorization_code -d code=$CODE -d redirect_uri=$REDIRECT_URI https://accounts.spotify.com/api/token`. and replace `$CLIENT_ID` `$CLIENT_SECRET` `$CODE` `$REDIRECT_URI` and with all your information from above. remember your `$REDIRECT_URI` must be in uri syntax, like my `https://trongtomo.com` will became `https%3A%2F%2Ftrongtomo.com`
*  Hit Enter and if there is errors check your curl commands again otherwise its will return an String for u, copy and paste all of that in your favourite editor like notepad or whatever, there is refresh token.

