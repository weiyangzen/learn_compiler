# Research: sources/gcc/gcc/testsuite/gcc.target/i386/lzcnt-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/lzcnt-4.c` is a runtime-oriented x86 regression for lzcnt 4. It executes a small harness and aborts or exits when observed behavior diverges from the expected contract.

## Important APIs/Data Structures
- Defined functions: `calc_lzcnt_u32, lzcnt_test`.
- File-scope state or operands under test: `i, res, src`.

## Control Flow
The executable path enters `calc_lzcnt_u32` and drives a short scenario-specific harness. It also relies on included helper code. Most runtime checks reduce to straight-line comparisons followed by `abort`, `exit`, or silent success.

## Dependencies
Included headers: `<x86intrin.h>, "lzcnt-check.h"`. Direct compile options: `"-O2 -mlzcnt -fno-inline"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. It also composes with local testsuite helpers such as `"lzcnt-check.h"`.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -mlzcnt -fno-inline"`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
