# Research: sources/gcc/gcc/m2/gm2-libs-iso/IOChanUtils.def

## Purpose
Declares helpers that extract higher-level file metadata from `IOChan` channel identifiers.

## Important APIs/Data Structures
- Exported procedures: GetFileName (c: IOChan.ChanId) : String, GetFile (c: IOChan.ChanId) : File
- Imported modules: FROM DynamicStrings IMPORT String ;, FROM FIO IMPORT File ;, IMPORT IOChan ;

## Control Flow
This file is interface-only: it declares exported types, constants, and procedures but contains no executable implementation. Control flow therefore lives in the matching implementation module or compiler builtins, while this file fixes the source-level contract that importing Modula-2 code depends on.

## Dependencies
Direct module dependencies are declared through imports: FROM DynamicStrings IMPORT String ;, FROM FIO IMPORT File ;, IMPORT IOChan ;.

## Integration Points
The module lives in `gm2-libs-iso`, so it participates in the ISO-library surface exposed to user Modula-2 programs and depends on consistent matching implementations elsewhere in the runtime.

## Risks
Because this file is an interface contract, the main risk is declaration drift: parameter lists, enum ordering, or exception semantics can diverge from the backing implementation without being obvious at the call site.

## Test/Build Signals
There is no executable body here, so the main signals are successful compilation/import resolution by `gm2` and successful linkage against an implementation module that matches the exported signatures. Any regression will usually surface as interface mismatch, missing symbols, or behavior differences in higher-level library tests.
