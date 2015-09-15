discussion in https://github.com/w3c-social/social-web/issues/2

Recommended phases for implementation of [3 main deliverables of Social WG](http://www.w3.org/2013/socialweb/social-wg-charter.html#deliverables)

## Social Data Model & Syntax

* Single JSON file with representation of all the data with URLs on **>= 3 (sub)domains**

### Data Model Requirements

* URI based
* preferably HTTP(S) URLs
* structured data and binary blobs
* multilingual
* extensible
* allows convergence of independently developed extensions (vocabularies)
* allows publishing personal data across multiple domains

### Syntax Requirements

* JSON based
* supports identifiers with fragment (#) URIs
* works with streaming (a plus, not hard requirement)

## Social API

* Data from Social Data & Syntax deployed across at **>= 3 (sub)domains**
* Shared internal state between those >= 3 (sub)domains to mock out federation

### API Requirements

* read & write
* follow your nose
* full text search
* query structured data
* real time (a plus, not hard requirement)
* federated queries (a plus, not hard requirement)

## Federation

* Removed shared shared state between those **>= 3 (sub)domains** by switching to federation

### Federation Requirements

* notifications
* syndication
* aggregation, Indexing, Search Engines

