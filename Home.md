Welcome to the discou-rest wiki!

# DISCOU Rest Service

## Get relevant entities from a text:
```
Service:	http://discou.info/discou-services/entities2
Method:		GET|POST
Parameters:
		text: the text in which detect topics
Returns:	application/json
Note:		
		This is a stateless service
Example:
http://discou.info/discou-services/entities2?text=This%20unit%20is%20on%20Christopher%20Marlowe's%20famous%20play%20Doctor%20Faustus.%20It%20considers%20the%20play%20in%20relation%20to%20Marlowe's%20own%20reputation%20as%20a%20rule-breaker%20and%20outsider%20and%20asks%20whether%20the%20play%20criticises%20or%20seeks%20to%20arouse%20audience%20sympathy%20for%20its%20protagonist%2C%20who%20sells%20his%20soul%20to%20the%20devil%20in%20exchange%20for%2024%20years%20of%20power%20and%20pleasure.%20Is%20this%20pioneering%20drama%20a%20medieval%20morality%20play%20or%20a%20tragedy%3F
```
## Index the entities (it is the query):
```
Service:	http://discou.info/discou-services/index
Method:		POST
Parameters:
		uri: the identifier to associate with the query
		entities: a space separated set of entities (uris) that form the query. 
Returs:		application/json (status message)
Note:		
		The more the uri of an entity is repeated in the entities param, the more it is relevant for the query
Example:
do a POST with:
		uri:	urn:custom-search:12345678
		entities: http://dbpedia.org/resource/Christopher_Marlowe http://dbpedia.org/resource/Christopher_Marlowe http://dbpedia.org/resource/Christopher_Marlowe http://dbpedia.org/resource/Christopher_Marlowe http://dbpedia.org/resource/Christopher_Marlowe http://dbpedia.org/resource/Christopher_Marlowe http://dbpedia.org/resource/Christopher_Marlowe  http://dbpedia.org/resource/Play_%28theatre%29 http://dbpedia.org/resource/Play_%28theatre%29 http://dbpedia.org/resource/Play_%28theatre%29 http://dbpedia.org/resource/Play_%28theatre%29 http://dbpedia.org/resource/Play_%28theatre%29 http://dbpedia.org/resource/Play_%28theatre%29 http://dbpedia.org/resource/Play_%28theatre%29 http://dbpedia.org/resource/Play_%28theatre%29 http://dbpedia.org/resource/Soul http://dbpedia.org/resource/Soul http://dbpedia.org/resource/Soul http://dbpedia.org/resource/Soul http://dbpedia.org/resource/Soul http://dbpedia.org/resource/Soul http://dbpedia.org/resource/Soul http://dbpedia.org/resource/Reputation http://dbpedia.org/resource/Reputation http://dbpedia.org/resource/Reputation http://dbpedia.org/resource/Reputation http://dbpedia.org/resource/Reputation http://dbpedia.org/resource/Millennium http://dbpedia.org/resource/Millennium http://dbpedia.org/resource/Millennium http://dbpedia.org/resource/Millennium http://dbpedia.org/resource/Millennium http://dbpedia.org/resource/Millennium http://dbpedia.org/resource/Deity_%28comics%29 http://dbpedia.org/resource/Outsiders_%28comics%29 http://dbpedia.org/resource/Outsiders_%28comics%29 http://dbpedia.org/resource/Outsiders_%28comics%29 http://dbpedia.org/resource/Pioneering_%28Bah%C3%A1%27%C3%AD%29 http://dbpedia.org/resource/Pioneering_%28Bah%C3%A1%27%C3%AD%29 http://dbpedia.org/resource/Big_Time_Rush http://dbpedia.org/resource/Big_Time_Rush http://dbpedia.org/resource/Big_Time_Rush
```

## Search similar resources:
```
Service:	http://discou.info/discou-services/search 
Method: 	GET
Parameters:
		uri: the resource, being an indexed query OR a data.open.ac.uk indexed open learn resource (examples here [1])
		nb: the desired number of results
Returns:	text/plain (being a JSON)

Examples:
http://discou.info/discou-services/search?uri=http%3A%2F%2Fdata.open.ac.uk%2Fopenlearn%2Fexplore%2Freading-the-renaissance&nb=10
http://discou.info/discou-services/search?uri=http%3A%2F%2Fdata.open.ac.uk%2Fopenlearn%2Fexplore%2Fcrowd-pressure-confused-the-terms-used-the-programme&nb=30
```
## Explain relation between two resources:
```
Service:	http://discou.info/discou-services/summary
Method: GET
Parameters:
	uri1, uri2
Returns:	text/plain (being JSON)
Example:
http://discou.info/discou-services/summary?uri1=http%3A%2F%2Fdata.open.ac.uk%2Fpodcast%2Fae351fce62c83303a87b1e5b728d93a4&uri2=http%3A%2F%2Fdata.open.ac.uk%2Fpodcast%2F6bede8a20495067391ed1b778b7eea66
```

[1] Examples resources:
```
http://data.open.ac.uk/openlearn/explore/crowd-pressure-confused-the-terms-used-the-programme
http://data.open.ac.uk/openlearn/s177_1
http://data.open.ac.uk/openlearn/mu120_3
http://data.open.ac.uk/podcast/6bede8a20495067391ed1b778b7eea66
http://data.open.ac.uk/podcast/7df895ac85b6367e9217ab8d984d8f49
http://data.open.ac.uk/openlearn/explore/reading-the-renaissance
```