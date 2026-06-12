# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/cw-bug-3.c

## Purpose
- Provides a tiny compile-time regression for a global `vector signed short` initializer with nontrivial literal contents.
- The likely failure mode is parser or static-initializer mishandling rather than runtime execution.

## Important APIs and Data Structures
- The only data structure is `hamming_window[1]`, initialized with eight signed-short lane constants.
- No functions or intrinsics are present beyond the vector type itself from `<altivec.h>`.

## Control Flow
- The file has no executable control flow; all work happens in static initialization.
- Compilation must accept the vector literal in global storage and lay it out correctly.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This source integrates with the front end's handling of VMX vector initializers in static storage.
- It complements larger initializer regressions like `5-10.c` by using a single realistic table object.

## Risks
- There is no runtime readback or comparison of the initialized data.
- Only a narrow literal shape is covered, so broader initializer bugs require other tests.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- The explicit compile-only directive makes initializer acceptance the whole pass condition.
- GCC testsuite directives mark this translation unit as a compile-only regression.
