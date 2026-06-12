# Research: sources/bison/examples/d/simple/Makefile

## Purpose
This standalone Makefile builds the simpler pull-parser D calculator example from a grammar-generated D file. It mirrors the structure of the push-parser D Makefile but targets the less advanced example.

## Important APIs/Data Structures
Important interfaces are `BISON`, `DC`, the `%.y -> %.d/.html/.gv` generation rule, the generic D compile rule, and `clean`. The Makefile assumes Bison emits a self-contained D source file.

## Control Flow
A normal build generates `calc.d`, compiles it with `dmd`, and leaves the resulting executable available through `run`. `clean` removes generated reports, the generated D source, the executable, and object files.

## Dependencies
It depends on GNU Make, Bison with D support, and the D compiler named by `DC`. No auxiliary sources are referenced.

## Integration Points
This file corresponds to `d/simple/local.mk` and the simpler D grammar in `d/simple/calc.y`. Together they provide the smallest D backend demonstration in this work item.

## Risks
Its risks match the other standalone D recipe: tool availability, backend compatibility, and lack of portability abstraction. If the generated D API changes, this file must be updated manually.

## Test/Build Signals
Signals include successful generation of `calc.d`, compilation to `calc`, and cleanup of the emitted `.html`, `.gv`, and `.xml` reports. The `run` target makes the intended interactive usage explicit.
