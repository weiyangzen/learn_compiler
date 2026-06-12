# Research: sources/gcc/gcc/testsuite/gm2/projects/pim/run/pass/random/StoreCoords.def

## Purpose
Defines the Modula-2 interface `StoreCoords` for its testsuite scenario. The file fixes the exported contract that companion modules, C stubs, or C++ harnesses compile against.

## Important APIs/Data Structures
Primary module: `StoreCoords`. Qualified exports: InitCoords, KillCoords, GetAndDeleteRandomCoord, AddCoord, CoordsExist. Procedure declarations: InitCoords, KillCoords, GetAndDeleteRandomCoord, AddCoord, CoordsExist.

## Control Flow
As a definition module, runtime flow is indirect: importing code calls procedures such as InitCoords, KillCoords, GetAndDeleteRandomCoord, AddCoord, CoordsExist, while this file only freezes signatures, exported names, and data layout expectations.

## Dependencies
Testsuite mode inferred from path: `run`. The module also depends on a matching implementation, client, or foreign stub elsewhere in the same testcase family.

## Integration Points
The definition module is the main integration seam for GM2 tests: importer modules, generated code, and optional C/C++ stubs must agree with its exported names and data shapes.

## Risks
Many GM2 files are interface-only, so they verify contract shape more than deep runtime behavior. Opaque or small interface modules can miss mismatches that only appear in richer implementation modules.

## Test/Build Signals
Testsuite mode inferred from path: `run`. Compile, link, or runtime acceptance is driven by whichever GM2 harness imports this definition module.
