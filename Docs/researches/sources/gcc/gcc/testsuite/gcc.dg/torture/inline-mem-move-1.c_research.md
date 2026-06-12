# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/inline-mem-move-1.c

## Purpose
This file checks GCC's inline string-operation expansion for `inline-mem-move-1.c`. It ensures optimized `memcpy`, `memcmp`, `memmove`, or `memset` lowering preserves behavior while avoiding unwanted library calls.

## Important APIs/Data Structures
Important APIs are the builtin memory routines referenced in the file, any local wrapper such as none beyond the translation unit itself, and DejaGnu assembler scans that inspect whether libc calls remain.

## Control Flow
The test initializes small buffers, invokes the builtin or wrapper under the requested inline-string options, and then validates data contents or scans the assembler for absence of fallback call sequences.

## Dependencies
Direct includes: `../../gcc.c-torture/execute/builtins/memmove.c`, `../../gcc.c-torture/execute/builtins/lib/main.c`. Local test helpers: `../../gcc.c-torture/execute/builtins/memmove.c`, `../../gcc.c-torture/execute/builtins/lib/main.c`.

## Integration Points
Integration points are target-specific stringop expanders, command-line knobs like `-finline-stringops=memcpy`, and sometimes included sibling tests that supply more exhaustive buffer scenarios. Relevant DejaGnu hooks include `dg-do run `, `dg-options "-finline-stringops=memmove -save-temps -g0 -fno-lto" `.

## Risks
The main risks are incorrect overlap handling, partial-copy bugs on a target expander, or optimizer fallback that reintroduces library calls contrary to the test's expectation.

## Test/Build Signals
This file is exercised in `run` mode. Signals combine runtime buffer comparisons with `dg-final` assembler assertions such as `scan-assembler-not` for a symbol like `memcpy`.
