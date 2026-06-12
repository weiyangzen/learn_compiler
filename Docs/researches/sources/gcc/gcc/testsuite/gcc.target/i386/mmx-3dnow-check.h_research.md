# Research: sources/gcc/gcc/testsuite/gcc.target/i386/mmx-3dnow-check.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/mmx-3dnow-check.h` is a shared i386 testsuite header that centralizes mmx 3dnow check helpers, macros, or runtime gating for sibling test files.

## Important APIs/Data Structures
- Defined functions: `do_test, main`.

## Control Flow
This header contributes control flow indirectly. Companion tests include it, then route execution or assembler matching through the helpers and macros it defines.

## Dependencies
Included headers: `<stdio.h>, <stdlib.h>, "cpuid.h"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. It also composes with local testsuite helpers such as `"cpuid.h"`.

## Risks
The main risk is silent drift between source intent and backend behavior if expectations become narrower than the feature under test.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
