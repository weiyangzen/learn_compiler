# Research: sources/gcc/gcc/m2/gm2-libs-coroutines/Executive.def

## Purpose
Declares the coroutine-library executive API for processes, semaphores, scheduling, and debugging.

## Important APIs/Data Structures
- Types/constants: SEMAPHORE ;, DESCRIPTOR ;
- Exported procedures: InitProcess (p: PROC, KillProcess, Resume (d: DESCRIPTOR) : DESCRIPTOR, Suspend, InitSemaphore (v: CARDINAL, Wait (s: SEMAPHORE), Signal (s: SEMAPHORE), WaitForIO (VectorNo: CARDINAL)

## Control Flow
This file is interface-only: it declares exported types, constants, and procedures but contains no executable implementation. Control flow therefore lives in the matching implementation module or compiler builtins, while this file fixes the source-level contract that importing Modula-2 code depends on.

## Dependencies
The module is largely self-contained at the declaration level and relies mainly on its eventual implementation module and compiler builtins.

## Integration Points
The module lives in `gm2-libs-coroutines`, so it is part of the coroutine/process library stack and is consumed by runtime code expecting these process and scheduling contracts.

## Risks
Because this file is an interface contract, the main risk is declaration drift: parameter lists, enum ordering, or exception semantics can diverge from the backing implementation without being obvious at the call site.

## Test/Build Signals
There is no executable body here, so the main signals are successful compilation/import resolution by `gm2` and successful linkage against an implementation module that matches the exported signatures. Any regression will usually surface as interface mismatch, missing symbols, or behavior differences in higher-level library tests.
