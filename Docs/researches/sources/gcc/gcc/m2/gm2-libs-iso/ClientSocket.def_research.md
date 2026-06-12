# Research: sources/gcc/gcc/m2/gm2-libs-iso/ClientSocket.def

## Purpose
Declares the ISO socket-channel open/close/query interface for client network connections.

## Important APIs/Data Structures
- Exported procedures: OpenSocket (VAR cid: ChanId, Close (VAR cid: ChanId), IsSocket (cid: ChanId) : BOOLEAN
- Imported modules: FROM IOChan IMPORT ChanId ;, FROM ChanConsts IMPORT FlagSet, OpenResults ;

## Control Flow
This file is interface-only: it declares exported types, constants, and procedures but contains no executable implementation. Control flow therefore lives in the matching implementation module or compiler builtins, while this file fixes the source-level contract that importing Modula-2 code depends on.

## Dependencies
Direct module dependencies are declared through imports: FROM IOChan IMPORT ChanId ;, FROM ChanConsts IMPORT FlagSet, OpenResults ;.

## Integration Points
The module lives in `gm2-libs-iso`, so it participates in the ISO-library surface exposed to user Modula-2 programs and depends on consistent matching implementations elsewhere in the runtime.

## Risks
Because this file is an interface contract, the main risk is declaration drift: parameter lists, enum ordering, or exception semantics can diverge from the backing implementation without being obvious at the call site.

## Test/Build Signals
There is no executable body here, so the main signals are successful compilation/import resolution by `gm2` and successful linkage against an implementation module that matches the exported signatures. Any regression will usually surface as interface mismatch, missing symbols, or behavior differences in higher-level library tests.
