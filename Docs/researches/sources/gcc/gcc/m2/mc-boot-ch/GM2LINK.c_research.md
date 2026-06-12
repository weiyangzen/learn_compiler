# Research: sources/gcc/gcc/m2/mc-boot-ch/GM2LINK.c

## Purpose
Defines handwritten global linkage controls for mc builds using a static scaffold.

## Important APIs/Data Structures
Exports two globals: `int M2LINK_StaticInitialization = 1;` and `char *M2LINK_ForcedModuleInitOrder = NULL;`. There are no functions or structs.

## Control Flow
There is no executable control flow. The file contributes configuration data that other startup/link modules can inspect to decide initialization behavior.

## Dependencies
Depends on consumers elsewhere in the runtime or generated code knowing these global names and semantics.

## Integration Points
This file is part of the mc boot scaffolding and likely cooperates with generated module initialization code and scaffold options driven from the frontend/driver.

## Risks
Semantics are entirely convention-based here. If consumers change the meaning of static initialization or expected module-order strings, this file will continue compiling while behavior drifts.

## Test/Build Signals
Build signal is successful linkage with references to the two globals resolved. Runtime validation should confirm that static initialization mode is actually selected and that a non-`NULL` forced order, when provided elsewhere, is honored.
