# Research: sources/gcc/libgcc/config/stormy16/popcounthi2.c

## Purpose
Acts as a thin Stormy16 wrapper that selects `XSTORMY16_POPCOUNTHI2` support from `lib2funcs.c`, allowing the build system to compile one libgcc helper entrypoint from the shared implementation body.

## Important APIs/Data Structures
- Key macros/constants: XSTORMY16_POPCOUNTHI2.
- Included headers: "lib2funcs.c".

## Control Flow
This file is mostly declarative: its control flow comes from the surrounding libgcc build or startup sequence that consumes these definitions.

## Dependencies
- Direct headers: "lib2funcs.c".

## Integration Points
- Participates in the fine-grained Stormy16 libgcc build where each wrapper object contributes one helper symbol from the shared implementation file.

## Risks
- The main risk is ABI drift between this target-specific file and the compiler/runtime code that assumes its exact semantics.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: wrapper files are intentionally tiny; their presence is validated by the shared `lib2funcs.c` body compiling with each selector macro.
