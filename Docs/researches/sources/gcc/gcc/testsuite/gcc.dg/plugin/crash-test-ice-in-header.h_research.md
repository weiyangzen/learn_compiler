# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-ice-in-header.h

## Purpose
Provides the header-side wrapper that triggers the crash plugin from inside included source rather than directly in the main file.

## Important APIs/Data Structures
- Key callable symbols: `inject_ice`, `test_inject_ice`.

## Control Flow
There is no standalone execution path in this file. Control flow comes from how other listed translation units include or import it, often repeatedly, to change parsing, packing, or crash-origin context.

## Dependencies
- The file depends mostly on the DejaGNU harness and whatever front-end defaults apply to the selected language mode.

## Integration Points
- Listed-file consumers or companions: `sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-ice-in-header-sarif-2.1.c`, `sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-ice-in-header-sarif-2.2.c`, `sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-ice-in-header-sarif-2_1.py`, `sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-ice-in-header-sarif-2_2.py`.
- Integration point: this TU is meaningful only when compiled with the matching plugin or diagnostic output mode requested by its `dg-options`.

## Risks
- The source often does very little by itself; failures may come from plugin registration, output serialization, or test harness post-processing rather than C semantics.

## Test/Build Signals
- Harness mode: `compile`.
