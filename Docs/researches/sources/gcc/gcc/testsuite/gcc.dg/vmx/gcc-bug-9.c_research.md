# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-9.c

## Purpose
- Acts as a minimal regression for a global `vector signed short` object initialized with signed lane constants.
- The source isolates static vector initialization without any function or control-flow noise.

## Important APIs and Data Structures
- Global `_j` is the only data structure and uses a signed-short vector literal with mixed positive and negative values.
- No intrinsics are involved beyond the vector type from `<altivec.h>`.

## Control Flow
- All behavior occurs at file scope during initialization.
- Compilation must accept the literal and allocate the object in static storage.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- The file integrates with static data emission for VMX vector objects.
- It is the scalar-free counterpart to the richer aggregate initializer in `gcc-bug-8.c`.

## Risks
- There is no runtime readback, so lane-order or encoding bugs are not semantically checked here.
- Coverage is deliberately narrow to keep diagnosis simple.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- `dg-do compile` makes successful static initialization acceptance the only signal.
- GCC testsuite directives mark this translation unit as a compile-only regression.
