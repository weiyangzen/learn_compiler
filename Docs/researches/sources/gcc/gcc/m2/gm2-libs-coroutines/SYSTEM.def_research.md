# Research: sources/gcc/gcc/m2/gm2-libs-coroutines/SYSTEM.def

## Purpose
Declares low-level system and coroutine primitives, plus compiler builtins, for the coroutine library flavor of GNU Modula-2.

## Important APIs/Data Structures
- Types/constants: PROCESS = RECORD context: INTEGER ;, END ;
- Exported procedures: TRANSFER (VAR p1: PROCESS, NEWPROCESS (p: PROC, IOTRANSFER (VAR First, Second: PROCESS, LISTEN, ListenLoop, TurnInterrupts (to: PROTECTION) : PROTECTION, ADR (VAR v: <anytype>): ADDRESS, SIZE (v: <type>) : ZType
- Imported modules: FROM COROUTINES IMPORT PROTECTION ;

## Control Flow
This file is interface-only: it declares exported types, constants, and procedures but contains no executable implementation. Control flow therefore lives in the matching implementation module or compiler builtins, while this file fixes the source-level contract that importing Modula-2 code depends on.

## Dependencies
Direct module dependencies are declared through imports: FROM COROUTINES IMPORT PROTECTION ;.

## Integration Points
The module lives in `gm2-libs-coroutines`, so it is part of the coroutine/process library stack and is consumed by runtime code expecting these process and scheduling contracts.

## Risks
Because this file is an interface contract, the main risk is declaration drift: parameter lists, enum ordering, or exception semantics can diverge from the backing implementation without being obvious at the call site.

## Test/Build Signals
There is no executable body here, so the main signals are successful compilation/import resolution by `gm2` and successful linkage against an implementation module that matches the exported signatures. Any regression will usually surface as interface mismatch, missing symbols, or behavior differences in higher-level library tests.
