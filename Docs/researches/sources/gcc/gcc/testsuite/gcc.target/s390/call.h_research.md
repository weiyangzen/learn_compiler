# Research: sources/gcc/gcc/testsuite/gcc.target/s390/call.h

## Purpose
This header-backed s390 helper encapsulates reusable code for s390 call sequence and symbol
reference lowering, so companion tests can include it without repeating ABI-sensitive logic. The
source drives the backend through helper routines such as usefoo, usefoostatic, usefooweak.

## Important APIs/Data Structures
Defined functions: usefoo, usefoostatic, usefooweak. Standalone declarations/prototypes: foo,
foostatic, fooweak. Attributes/annotations affecting codegen: __attribute__. Because this file is a
header, the exported helper routines are designed to be consumed by neighboring translation units
rather than linked alone.

## Control Flow
Control flow is distributed across small helper routines; each function is intended to be inlined or
called by a separate testcase. The translation unit defines 3 function(s), with prominent entry
points usefoo, usefoostatic, usefooweak. Return statements appear 5 time(s), which is typical for
concise backend probes.

## Dependencies
The file has no explicit includes; its primary dependency is the GCC testsuite harness and the named
target backend.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the s390 backend and relies on target
command-line options embedded in the source.

## Risks
The main risk is accidental overfitting to one backend implementation detail while broader target
semantics evolve.

## Test/Build Signals
