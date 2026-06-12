# Research: sources/gcc/gcc/m2/gm2-libs-iso/COROUTINES.def

## Purpose
Declares the ISO coroutine and interrupt-handling interface built on top of GNU Modula-2 runtime support.

## Important APIs/Data Structures
- Types/constants: COROUTINE ;, INTERRUPTSOURCE = CARDINAL ;, PROTECTION = [UnassignedPriority..7] ;
- Exported procedures: NEWCOROUTINE (procBody: PROC, TRANSFER (VAR from: COROUTINE, IOTRANSFER (VAR from: COROUTINE, ATTACH (source: INTERRUPTSOURCE), DETACH (source: INTERRUPTSOURCE), IsATTACHED (source: INTERRUPTSOURCE): BOOLEAN, HANDLER (source: INTERRUPTSOURCE): COROUTINE, CURRENT (): COROUTINE
- Imported modules: IMPORT SYSTEM ;

## Control Flow
This file is interface-only: it declares exported types, constants, and procedures but contains no executable implementation. Control flow therefore lives in the matching implementation module or compiler builtins, while this file fixes the source-level contract that importing Modula-2 code depends on.

## Dependencies
Direct module dependencies are declared through imports: IMPORT SYSTEM ;.

## Integration Points
The module lives in `gm2-libs-iso`, so it participates in the ISO-library surface exposed to user Modula-2 programs and depends on consistent matching implementations elsewhere in the runtime.

## Risks
Because this file is an interface contract, the main risk is declaration drift: parameter lists, enum ordering, or exception semantics can diverge from the backing implementation without being obvious at the call site.

## Test/Build Signals
There is no executable body here, so the main signals are successful compilation/import resolution by `gm2` and successful linkage against an implementation module that matches the exported signatures. Any regression will usually surface as interface mismatch, missing symbols, or behavior differences in higher-level library tests.
