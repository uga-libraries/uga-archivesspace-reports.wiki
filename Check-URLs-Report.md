# Code Structure
There are 3 requirements: 'json', 'uri', 'net/http'

## Class CheckUrls
`register_report` - this is the part where any parameters are listed. No parameters are needed for this report.


### log()
This method writes a string to the ArchivesSpace console.

#### Parameters
1. s (str): the string to write to the log and console

### query
This methods logs outputs in the console and fetches info from the ArchivesSpace database and add the results to the results array.

#### Returns
1. results (array): an array of results from fetch_notes()

The following fields are queried and retrieved:
1. Digital Object File Versions
2. Resource Notes
3. Archival Object Notes
4. Digital Object Notes
5. Digital Object Component Notes
6. Subject Scope and Contents Notes
7. Agent Person Notes
8. Agent Corporate Entity Notes
9. Agent Family Notes
10. Agent Software Notes


### fetch_notes()
This method retrieves a database query, parses the results and adds them to the notes_results array.

#### Parameters
1. query (method): a SQL statement that retrieves data from the ArchivesSpace database.
2. digital_object (bool, optional): if digital_object is True, then set the identifier, note_type, and the URL is fed directly to check_url() method.
3. raw_notes (bool, optional): if raw_notes is True, then take the result and parse them, feed it into grab_urls() method, and note_type.

#### Returns
1. note_results (array): a list of results for each captured URL and its http response.

#### Code Structure
`note_results` - sets an empty array to store the results
`notes_content = db.fetch(query)` - fetch from the database the query passed to fetch_notes()
##### `notes_content.each do |result|`
Iterate over the notes in notes_content, reviewing the results setting the repository and identifier (filter the identifier if it is returned, and if it's an array, iterate through it and add dashes in between each part of the identifier).

Then determine if any of the optional parameters are true and if they are, set the identifier, URL, response, and note_type.

Then if the response from the captured URL is not nil (is not empty), then log the repository, identifier, note_type, url, and response to the console, as well as adding a hash to note_results array containing the same info.


### grab_urls()
This method takes a hash and searches for content, formats it, matches it with regex, checks the matched content and returns the response, url, and note_type

#### Parameters
1. notes (hash): the content from notes returned from results.

#### Code Structure
This method takes a hash and iterates through it checking for 'content' key, grab the value of that key, then format it into a string, removing any newlines or combining multiple notes if it's an array into one string. After formatting the value, then pass it through the match_regex() method to search for and match any URLs found in the formatted notes. If match_regex() returns a result, take the result and assign it to `url_text` to then pass to check_url() method and return the response. After retrieving the response, set the note_type and return an array containing the `url_text`, `url_response`, and `note_type`.


### match_regex()
This method checks the input string against a regular expression and if it matches, returns the match as a string.

#### Parameters
1. text (str): the string passed from grab_urls() method.


### check_url()
This method takes a URL and checks the response. If there was an error with the URL, it returns an error.

#### Parameters
1. url (str): the url text to determine its response.

#### Code Structure
Set the URL using URI class, then use `Net::HTTP.get_response(uri)` to get the response, then check if the response is not 200 (successful response), then return response_code. If there is an error retrieving the URL, then assign "Error with URL: #{url}" as response_code.

### resource_notes
The SQL query to return all notes for every resource in every repository for an ArchivesSpace instance.


### archival_object_notes
The SQL query to return all notes for every archival object in every repository for an ArchivesSpace instance.


### digital_object_notes
The SQL query to return all notes for digital objects in every repository for an ArchivesSpace instance.


### digital_object_component_notes
The SQL query to return all notes for digital object components in every repository for an ArchivesSpace instance.


### subject_scope_notes
The SQL query to return all scope and content notes for subjects in every repository for an ArchivesSpace instance.


### agent_person_notes
The SQL query to return all notes for person agents in every repository for an ArchivesSpace instance.


### agent_corporate_entity_notes
The SQL query to return all notes for corporate entity agents in every repository for an ArchivesSpace instance.


### agent_family_notes
The SQL query to return all notes for family agents in every repository for an ArchivesSpace instance.


### agent_software_notes
The SQL query to return all notes for software agents in every repository for an ArchivesSpace instance.


### file_versions
The SQL query to return all digital object file versions in every repository for an ArchivesSpace instance.