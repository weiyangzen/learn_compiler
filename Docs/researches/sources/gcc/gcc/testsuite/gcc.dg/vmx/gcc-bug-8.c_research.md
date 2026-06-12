# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-8.c

## Purpose
- Provides a static aggregate initializer for a struct that mixes scalar fields with multiple vector members of different element sizes.
- The test checks that GCC accepts and lays out complex global initializers containing VMX vectors inside ordinary C structs.

## Important APIs and Data Structures
- Struct `n001` contains `vector float`, `vector signed short`, and `vector unsigned short` members interleaved with scalar fields.
- Global instance `_i` initializes every field in one literal.

## Control Flow
- There is no executable control flow; all coverage is in static initialization.
- Compilation must accept the nested scalar/vector initializer syntax and emit consistent object layout.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This integrates with aggregate layout, scalar/vector initializer parsing, and static data emission.
- It complements the simpler global vector initializer in `gcc-bug-9.c` and the nested local aggregate tests in `gcc-bug-1.c` and `gcc-bug-2.c`.

## Risks
- No runtime reads confirm the initialized values or offsets.
- Only one aggregate shape is covered, so broader layout regressions require other cases.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- The file is explicitly compile-only.
- GCC testsuite directives mark this translation unit as a compile-only regression.
