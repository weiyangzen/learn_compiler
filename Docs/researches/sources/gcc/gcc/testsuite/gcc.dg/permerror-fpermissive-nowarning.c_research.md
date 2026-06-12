# Research: sources/gcc/gcc/testsuite/gcc.dg/permerror-fpermissive-nowarning.c

## Purpose
Checks that the permerror families from `permerror-default.c` can be fully silenced with `-Wno-*` while `-fpermissive` is active.

## Important APIs/Data Structures
- This file relies on small declarations, directives, and helper symbols rather than a large API surface.

## Control Flow
The functions are just containers for representative diagnostics. GCC parses the same family of implicit declarations, pointer/int conversions, incompatible pointers, and return mismatches under different option regimes, and the file checks whether they surface as errors, warnings, or nothing.

## Dependencies
- Source-level dependencies: `#include "permerror-default.c"`.
- Key harness options: `-std=gnu17 -fpermissive -Wno-implicit-function-declaration -Wno-implicit-int -Wno-int-conversion -Wno-incompatible-pointer-types -Wno-return-mismatch -Wno-declaration-missing-parameter-type`.

## Integration Points
- Integration point: the warning-to-permerror policy layer that maps front-end diagnostics to warnings or errors under different options.

## Risks
- The file is small, but its contract is still bound to the DejaGNU harness and the exact front-end behavior it encodes.

## Test/Build Signals
- Harness mode: `compile`.
