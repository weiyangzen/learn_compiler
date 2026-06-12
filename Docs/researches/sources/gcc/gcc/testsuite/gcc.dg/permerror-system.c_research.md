# Research: sources/gcc/gcc/testsuite/gcc.dg/permerror-system.c

## Purpose
Ensures permerrors still appear when the offending source is pulled in as a system header, even though directives inside the included file are ignored.

## Important APIs/Data Structures
- This file relies on small declarations, directives, and helper symbols rather than a large API surface.

## Control Flow
The functions are just containers for representative diagnostics. GCC parses the same family of implicit declarations, pointer/int conversions, incompatible pointers, and return mismatches under different option regimes, and the file checks whether they surface as errors, warnings, or nothing.

## Dependencies
- Source-level dependencies: `#include <gcc.dg/permerror-default.c>`.
- Key harness options: `-isystem ${srcdir}`.

## Integration Points
- Integration point: the warning-to-permerror policy layer that maps front-end diagnostics to warnings or errors under different options.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 30 errors.
