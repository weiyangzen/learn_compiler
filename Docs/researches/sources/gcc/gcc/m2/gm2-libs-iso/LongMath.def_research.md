# Research: sources/gcc/gcc/m2/gm2-libs-iso/LongMath.def

## Purpose
Declares `LONGREAL` math constants and transcendental operations.

## Important APIs/Data Structures
- Constants: pi = 3.1415926535897932384626433832795028841972;, exp1 = 2.7182818284590452353602874713526624977572;
- Exported procedures: __BUILTIN__ sqrt (x: LONGREAL): LONGREAL, __BUILTIN__ exp (x: LONGREAL): LONGREAL, __BUILTIN__ ln (x: LONGREAL): LONGREAL, __BUILTIN__ sin (x: LONGREAL): LONGREAL, __BUILTIN__ cos (x: LONGREAL): LONGREAL, tan (x: LONGREAL): LONGREAL, arcsin (x: LONGREAL): LONGREAL, arccos (x: LONGREAL): LONGREAL

## Control Flow
This file is interface-only: it declares exported types, constants, and procedures but contains no executable implementation. Control flow therefore lives in the matching implementation module or compiler builtins, while this file fixes the source-level contract that importing Modula-2 code depends on.

## Dependencies
The module is largely self-contained at the declaration level and relies mainly on its eventual implementation module and compiler builtins.

## Integration Points
The module lives in `gm2-libs-iso`, so it participates in the ISO-library surface exposed to user Modula-2 programs and depends on consistent matching implementations elsewhere in the runtime.

## Risks
Because this file is an interface contract, the main risk is declaration drift: parameter lists, enum ordering, or exception semantics can diverge from the backing implementation without being obvious at the call site.

## Test/Build Signals
There is no executable body here, so the main signals are successful compilation/import resolution by `gm2` and successful linkage against an implementation module that matches the exported signatures. Any regression will usually surface as interface mismatch, missing symbols, or behavior differences in higher-level library tests.
