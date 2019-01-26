# Logging Phases

## Collecting

For users' convenience, the logger may allow passing in args in variable combinations. 

This phase collect all the args and sort them into right groups to ease the following phases.

## Construction

In this phase, args and some options are used together to build a pure js object.

Some related works are:

* purify error
* add level
* add meta
* add timestamp
* ...

## Stringifying

Receiving the object built in the previous phase, it would be stringify to a json string.

## Printing

Receiving the json string, in this phase, it would be finally print to the proper output stream.
