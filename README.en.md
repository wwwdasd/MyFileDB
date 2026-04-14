# MYFILEDB
Lightweight File-Based KV Database

## Introduction
A lightweight file-based key-value database written in pure C/C++.
Header-only, out-of-the-box, supports multi-database management and full CRUD operations.
Suitable for course projects and small applications.

## Features
- Header-only library, no extra compilation
- Support multiple independent databases
- Full KV operations: set, get, update, delete, scan
- Persistent local file storage
- Simple and easy-to-use API

## Usage
1. Copy MYFILEDB.h to your project
2. Include the header: #include "MYFILEDB.h"
3. Use APIs directly

## API List
- initRoot: Initialize root node
- addDB: Create a new database
- openDataBase: Open a database
- set: Add a key-value pair
- get: Get value by key
- del: Delete a key-value pair
- update: Update a value
- scan: List all data
- closeDB: Close database

## Copyright
Personal project. All rights reserved. Unauthorized use is prohibited.