# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-7.c

## Purpose
- Exercises address passing for a mixed local frame containing seven scalar integers and one `vector float` local.
- The regression target is stack layout and pointer passing when a vector local coexists with many scalar locals.

## Important APIs and Data Structures
- Extern sink `referencen001` takes seven `int *` parameters and one `vector float *` parameter.
- Local variables `a1` through `a8` represent the frame layout under test.

## Control Flow
- `testn001` initializes all locals using a comma expression and then passes their addresses to the extern sink.
- There is no branching; the full test is whether the compiler can form and pass the addresses of every local correctly.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This file integrates with local stack allocation and alignment, especially for a vector object surrounded by scalar locals.
- It is related to `gcc-bug-i.c`, which probes a stack-alignment issue through inlining and unions.

## Risks
- Because the sink is external and no values are checked in this file, only compile-time and obvious calling-shape issues are covered.
- The many declared extern globals are unused here, so they mainly document the bug context rather than contribute to the local behavior.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- The `dg-do compile` marker confirms this is an acceptance and frame-layout regression source.
- GCC testsuite directives mark this translation unit as a compile-only regression.
