# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movdir64b.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/movdir64b.c` is a runtime-oriented x86 regression for movdir64b. It executes a small harness and aborts or exits when observed behavior diverges from the expected contract.

## Important APIs/Data Structures
- Defined functions: `main`.
- GCC builtins used directly: `__builtin_cpu_supports`.
- File-scope state or operands under test: `src`.

## Control Flow
The executable path enters `main` and drives a short scenario-specific harness. Most runtime checks reduce to straight-line comparisons followed by `abort`, `exit`, or silent success.

## Dependencies
Included headers: `<x86intrin.h>, <string.h>`. Direct compile options: `"-mmovdir64b -O2"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages.

## Risks
Behavioral checks can fail after legitimate ABI or runtime-environment changes if saved-register policy, host feature detection, or floating-point mode handling shifts.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-mmovdir64b -O2"`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
