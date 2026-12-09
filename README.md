# mcp-server-planning

Underlying API Selection

	The public application programming interface (API) that I will be using for this assignment is Numverify, which is an API that allows a user to look up and validate a phone number by retrieving the phone numbers accompanying information. This includes the phone number validity, its country and location, which 232 countries are claimed to be supported, local and international phone number versions, the phone carrier, the line type. An API like this would be significantly helpful for people that may be concerned of receiving spam calls but still do not want to miss potentially important calls. While I do not often receive spam calls, I tend to try and look up information for a phone number if they do not leave a voicemail. 
	Numverify works well for a Model Context Protocol (MCP) server as it consists of data that an AI agents can pull and then provide to users. For instance, a user could ask an AI agent to provide only the name of the individual that belongs to the entered phone number, and only that specific detail can be returned. This information would be available in an MCP server via standardized tools and resources.
	This representational state transfer application programming interface (RESTful API) service will have resource identification by having specified endpoints for each function area. For instance, an endpoint such as /api/phonelookup would take the user to a tab that provides them with a list of phone numbers and the number’s accompanying information that the user has already saved, whereas an endpoint like /api/phonelookup/8034567828 would pull up a specific phone number record belonging to that ID. The standard HTTP methods that will be used for deciding the actions occurring with resources consists of GET, POST, PUT, and DELETE, which is HTTP’s version of CRUD.
	Furthermore, the RESTful API service will support statelessness by each request only consisting of information that is independently needed to process the request, not needing to depend on any previous requests that may have been made. For instance, when a user requests a phone number lookup, the phone number itself will be in the request being made, nothing else. This then allows for each request to be processed separately from one another, supporting organized distinct data to be communicated amongst the MCP server and the RESTful API.

  
MCP Capability Mapping

This MCP server design requires the three essential MCP capabilities. These three capabilities are prompts, resources, and tools. Each of these features has unique applications and uses, giving an AI agent all of the interaction capabilities required for optimal usage.
Tools are the actions that the AI itself can run through specific commands. Each tool action will have a distinct command that can be run for it to be performed by the AI agent. The action commands will be as follows: lookup_number, save_lookup, get_record, update_record, and delete_record. 
The AI agent may seek up any information related to the phone number record using the lookup_number function. This will work by receiving a phone number as a string and returning a JavaScript object notation (JSON) response that includes the phone number's details. When the user requests it, the AI agent can store a lookup record using the save_lookup tool. After receiving the phone number and any remarks related to it as input, the AI will verify whether or not the record was saved. Any previously saved phone number searches are retrieved via the get_record tool, which returns a collection of records in JSON format that the AI agent may access and then provide to the user. Update_record is a tool that enables the AI agent to modify an existing phone number record according to user requests. The phone number’s unique ID number will be accepted as well as the information that is needed to be changed, with a returned confirmation of the phone number record being updated accordingly. Finally, the delete_record tool allows the AI agent remove a previously saved lookup record as long as the user has requested to do so. The agent will then take the phone number ID as input and then confirm the record deletion. All of these tools will be implemented by using the @mcp.tool() decorator. Every tool will feature a description of its use, as well as what the input parameters are and the return type. These tools will inform both the AI agent and the user to know what data values needs to be provided for each tool in order for it to successfully function.
Resources are different from tools as these are read-only information sources that AI is only able to access for context. This means that the AI cannot perform any actions or update information. Instead, they provide data that the AI can use for user responses. For this application, the resources will be phone-lookup://records and phone-lookup://records/{id}. The first mentioned resource provides access to any previously saved lookup records by using the GET /api/phone-lookup endpoint. The second resource mentioned will give access to a specific previously saved lookup record. The uniform resource identifier (URI) will look at the ID and then acknowledge the record being searched for and connect to the GET /api/phone-lookup/{id} endpoint. Both of these resources will be made by using the @mcp.resource() decorator. The URI structures will allow the MCP client to identify and ask for specific information from the RESTful API, providing the AI with access to any relevant information while preventing it from being able to alter records in any way. Essentially, a barrier like a window is being made, where the AI can view it, but not access it.
Finally, prompts are reusable AI instruction templates that guide an AI agent in system interactions. Prompts establish a framework for regular tasks and may allow certain variables in order to better retrieve the information requested by the user. The prompts that will be utilized regularly will be check_number and manage_lookups. Check_number will help the AI agent process a phone number request that is given by the user. It will also help in establishing request context and identify the information that is necessary prior to using the lookup_number tool. The manage_lookups prompt will help the AI agent for when a user requests to manage any saved lookup record. It will also help in determining if the user would like to retrieve, update, or delete a record and assess what information is necessary for the request to be completed. Both of these prompts will be made with the @mcp.prompt() decorator. Instructions will be provided and organization between the user and AI interaction will be supported. However, prompts will not be directly performing API requests or record changes. Prompts will only be useful for retrieving, presenting, and explaining retrieved data. 
With all of these internals considered, the MCP server is allowed to execute actions, retrieve read-only data, and have reusable instructions. Separating each of these capabilities helps break down or categorize AI agent varying interactions with the Numverify application.


Interaction Data Flow

  The MCP server will act as the glue that connects the AI agent and the Flask RESTful API to each other. This interaction data flow will consist of the MCP Host, Client, Server, and the already existing RESTful API. 
	The MCP Host is what provides us with a user interface where the user can interact with the AI agent. The Client is assigned the task of sending requests to the MCP server and then returning the response to the Host. The Server then receives the requests and identifies if a tool, resource, or prompt needs to be applied. The RESTful API then takes on the operation being requested and then communicates with Numverify when there is a new phone number lookup request.


Prompt Context & Parameter Extraction
	Prompts help the AI in collecting information necessary prior to requesting for an operation from the Server. They provide a framework for the tasks utilized and assist in avoiding unsuccessful/incomplete requests.
	The check_number prompt guides the user by advising them to provide a number. Once this number is provided, the AI agent can then utilize the lookup_number tool to request phone number information from the RESTful API. The manage_lookups prompt will aid the AI agent in understanding what the user would like to do with saved lookups. For instance, if the user wants to delete a record, the prompt will collect the ID and any information required for the request to succeed.
	Validation will occur for the tools prior to requests being shared to the RESTful API. For instance, if a phone number is missing, the tool will return an error message stating that it needs a valid phone number in order to continue. If the RESTful API is to return an error, the MCP Server gives a readable message letting the AI explain what error is occurring and explain what information is needed for the request to successfully occur.


Technology Stack
The MCP server for Numverify will be made with Python and the FastMCP framework. FastMCP equips us with the tools necessary for creating an MCP Server and registering tools, resources, and prompts. MCP Python SDK will then assist in communication by utilizing the Model Context Protocol.
Flask is going to be used for the RESTful API, and the Requests library will be used to help the MCP Server send HTTP requests to the endpoints. Requests will be supporting creating, retrieving, updating, and deleting phone number lookup records. JSON will be utilized for exchanging information amongst the Server and RESTful API.
In this application, a Python virtual environment will be established as to keep it separate from the rest of the system and other Python projects that may be downloaded, including the required installations. The uv package manager will be used to help set up the environment and install all required packages. Streamable HTTP will then be used for transport, letting MCP clients connect through an HTTP address. 
Finally, MCP inspector will be utilized the help in testing the MCP Server’s tools, resources, and prompts, as curl commands are not very efficient for testing in this context. GitHub will be used as the location for project file storage and its accompanying documentation.


Implementation Steps
1.	Create Project Directory:
Make a new file for the project via…
mkdir mcp-server-planning
Then open the folder via…
cd mcp-server-planning
2.	Establish Python Environment:
Set up the Python environment via…
Python -m venv .venv
Then active the Python environment via…
.venv\Scripts\activate
3.	Install Necessary Packages:
Install the packages necessary for making the MCP server and REST API communication via…
uv init .
uv add fastmcp mcp[cli] requests
4.	Create Main File:
Open up the folder in Visual Studio Code and then create a file named main.py . Then import the necessary packages and initialize the FastMCP server. This file will consist of the base code needed for connecting the MCP server to Numverify.
5.	Define MCP Tools:
Functions that let the AI agent communicate with the REST API will be established by using the @mcp.tool() decorator. Lookup, record saving, and record retrieval tools should come first are the key tools for this MCP Server. After receiving the required criteria, each tool will return its assigned data it has collected from the API.
6.	Define MCP Resources:
Read-only data will be described using the @mcp.resources() decorator, covering both general number lookups and specified lookups.
7.	Establish MCP Prompts:
The @mcp.prompt() decorator will allow for reusable prompts that will help the AI respond to requests for phone number search and number record management.
8.	Configure Server Transport:
The server will be configured using Streamable HTTP, and it will start by running main.py within a dedicated terminal. After that, the server will make MCP capabilities available to compatible clients using a local address, which is typically http://localhost:8000/. For the server to operate properly and not shut down, this needs to stay open.
9.	Test MCP Server:
There are several testing modes that could be used, such as Codex, Claude, or LM Studio. To connect to the server and test the MCP server’s tools, resources, and prompts with Numverify, MCP Inspector will be used for any needed debugging and Claude can be used for establishing workflows. Ensure that all functions are working properly by testing record management and phone number search features. Additionally, make sure that errors correctly describe the issue observed by posting the proper error message.

