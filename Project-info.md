...love console apps! they provide an easy way to test a concept which can later be a vital part of a big project.

This is a console application to test how to use the MailChimp 3.0 API Batch call to synchronize lists between MailChimp and Blackbaud CRM.

This is not a complete solution. But, hope it provides an idea on the steps to follow to make use of MailChimp's Batch operation API call.

Flow of operations (in the case of to get a list of members for a specific mailing list):
<ol>  
<li>Get id of the list which you'd like to get list of its members.</li>
<li>Make a batch operation API request to MailChimp to prepare list members for a specific list id.</li>
<li>Once a batch request is submitted, MailChimp returns a unique batch id to let you track the status of the operation. At this initial stage, the status of the batch is "pending".</li>
<li>Use the batch id to periodically check the status of the operation.</br>
NOTE: The best way to check if the operation is finished with no error is to check if the number of errored_operations = 0 and the status is "finished".</li>
<li>Once a batch operation is finished with no error, use the url provided in the response_body_url field to get the location of the gzipped tar JSON file/s which contain the result of the batch operation.</li>
<li>Download the file, extract the contents of the gzipped and tared JSON file/s. SharpZipLib provides a library that let's you do this with at ease.</br>
NOTE: I referred file(s) because, each JSON file contain a maximum of 1000 records. i.e., if you have more than 1000 records, you'll need to read the results from multiple JSON files. To help with this, you can put files into a unique folder.</li>
<li>Now you can deserialize the content of the JSON files and update the CRM's list. Unfortunately, at the time of this publication, the MailChimp API does not provide a way to filter the list members by custom (Merge) fields. Any querying should be done on the client (CRM) side.</li>
</ol>
