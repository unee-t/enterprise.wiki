# Overview:

This page document how new properties are created via the UNTE interface.

# Things to Keep in mind:

All properties are NOT equal.
We have:
- Level 1 properties (a Building)
- Level 2 properties (a Flat or a sub-division of a Level 1 property like a store or a parking lot).
- Level 3 properties (a Room or a sub-division of a Level 2 property)

There are some mandatory attributes that MUST be provided when we create a new property. These attributes are differents for Level 1, 2, and 3 properties.

We are using DIFFERENT scripts and DIFFERENT tables to manage and manipulte different types of properties (Level 1, 2, and 3). In other words a building is NOT created the same way as a flat is and a room is NOT created the same way a flat is.

All properties MUST be associated with a valid Unee-T Enterprise ID.

IF a property is:
1. Properly created in the UNTE interface AND 
2. Identified as a property that needs to be created in Unee-T
THEN a lambda call is made to the MEFE using the MEFE API to create a new unit in the Mongo and in the BZ databases.

The UNTE database schema has built-in internal controls, constraints and checks to make sure that we are not creating incorrect or incomplete records.

We are using Database Triggers, views and procedures to simplify and automate property creation and make sure that all is done as it should be.