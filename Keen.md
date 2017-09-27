Welcome to the vishnuvardhan wiki!
view data


curl https://api.keen.io/3.0/projects/5541f63e46f9a74bf8984dc3/queries/extraction? \
    -H "Authorization: 141a535e78fe5af9bc9e14f29b186ee690c5a45daff353e4597b2f6d57da796c14db63e2ae1a750b48c2c1328f94e1f179dd4b97e9a3e892cc1e640781256890213a0ad851d23dc64cad8d0da156fb009ad5e6998846a673991311bc140f30ba25e285705bd70745c6fcca355a46d195" \
    -H 'Content-Type: application/json' \
    -d "{
        \"event_collection\": \"pageviews\",
        \"timeframe\": \"this_14_days\",
        \"filters\": [
          {
            \"property_name\" : \"agency.id\",
            \"operator\" : \"eq\",
            \"property_value\" : 34502
          }
        ]
    }"

or 

curl "https://api.keen.io/3.0/projects/5541f63e46f9a74bf8984dc3/queries/extraction?api_key=141a535e78fe5af9bc9e14f29b186ee690c5a45daff353e4597b2f6d57da796c14db63e2ae1a750b48c2c1328f94e1f179dd4b97e9a3e892cc1e640781256890213a0ad851d23dc64cad8d0da156fb009ad5e6998846a673991311bc140f30ba25e285705bd70745c6fcca355a46d195&event_collection=pageviews&timeframe=this_14_days&filters=%5B%7B%22property_name%22%3A%22=agency.id%22%2C%22operator%22%3A%22eq%22%2C%22property_value%22%3A%22=34502%22%7D%5D"



*To delete:*


curl "https://api.keen.io/3.0/projects/5541f63e46f9a74bf8984dc3/events/pageviews?filters=%5B%7B%22property_name%22%3A%22agency.id%22%2C%22operator%22%3A%22eq%22%2C%22property_value%22%3A%2234502%22%7D%5D&timeframe=this_14_days" \
  -H "Authorization: 9606E4496036738B4671537A1A81436B" \
  -X DELETE

