Welcome to the AriadneMetadataIdentification wiki!
***
## What is it?
Ariadne Metadata Identification is a standalone java program exported from the Ariadne Harvester Identification submodule.Its role is to create global LO and LOM identifiers for metadata records located at filesystem.The created global identifiers are injected in the respective xml file.
***
## Requirements
The latest jdk should be installed from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
## How it works
First you should download it from [here](https://pithos.okeanos.grnet.gr/public/Qsn5VhjwBmgiAqLIwKLZ94) . Unrar it to a convenient place in your system.The unrared package should contain the following files:
* AriadneGIdentification.jar.
* AriadneGIdentification_lib folder.
* configure.properties file.

Edit the following attribute in the configure.properties file:
`identification.class` this attribute can have one of the following values:
* identification.class=org.ariadne.oai.utils.HashID
* org.ariadne.oai.utils.HarvesterUtils