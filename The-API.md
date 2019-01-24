# The API
## Introduction
The API is run using Python and the `Flask` class. It is a RESTful API and has multiple calls to Create, Update and Delete data within the database. The API methods are outlined below. The syntax for calls to the API are as like this:
```
http://<raspberry_pi_ip>:5000/<endpoint>[?][args=argsValue][&][args2=args2Value]
```
All examples below are using `curl` as the agent to make calls to the API

***

## GET Endpoints
### Get Drinks List
This will return a JSON containing a list of all the drinks in the database.

**Example:**
```
curl -X GET "http:/<raspberry_pi_ip>:5000/drinks"
```

***

## POST Endpoints
### Pour a drink
This will make the machine pour the drink with the specified number of shots, type of alcohol and type of mixer.

**Example:**
```
curl -X POST "http:/<raspberry_pi_ip>:5000/pour/<shots_number>?alcohol='<alcohol>'&mixer='<mixer>'"
```
`shots_number`, `alcohol` and `mixer` are all required.

### Flush a valve
This will open a specified valve for 10 seconds to flush it out.

**Example:**
```
curl -X POST "http:/<raspberry_pi_ip>:5000/<valve_number>"
```
`valve_number` is required.

***

## PATCH Methods
### Update timings
This will update the timings that the valve will be open for both an alcohol and/or a mixer for a given number of shots.

**Example:**
```
curl -X PATCH "http:/<raspberry_pi_ip>:5000/pour/<shots_number>?drinkType='<drink_type>'&time=<time>"
```
`shots_number`, `drink_type` and `time` is required.

`drink_type` can be either `alcoholTime` or `mixerTime`.


### Update valves
This will allow you to update the pins on the Raspberry Pi that each valve is connected to, which drinks is connected to which valve and what type of drink is connected to the valve.

**Example:**
```
curl -X PATCH "http:/<raspberry_pi_ip>:5000/<valve_number>?valvePin=<valve_pin>&valveDrink='<valve_drink>'&valveType='<valve_type'"
```
`valve_number` is required

`valvePin` & <valve_pin` are optional

`valveDrink` & <valve_drink` are optional

`valveType` & <valve_type` are optional