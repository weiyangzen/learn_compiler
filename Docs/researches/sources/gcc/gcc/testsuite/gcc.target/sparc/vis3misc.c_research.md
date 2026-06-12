# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/vis3misc.c

## Purpose
This SPARC VIS-focused test validates that a builtin or expression maps to the intended VIS/VIS3/VIS4 instruction rather than a slower fallback expansion.

## Important APIs/Data Structures
Functions under test: `test_fchksm16`, `test_pdistn`, `test_fmean16`, `test_fpadd64`, `test_fpsub64`. Compiler builtins: `__builtin_vis_fchksm16`, `__builtin_vis_fmean16`, `__builtin_vis_fpadd64`, `__builtin_vis_fpsub64`, `__builtin_vis_pdistn`. Target intrinsics/macros: `_attribute__()`, `_builtin_vis_fchksm16()`, `_builtin_vis_fmean16()`, `_builtin_vis_fpadd64()`, `_builtin_vis_fpsub64()`, `_builtin_vis_pdistn()`. Notable typedefs/data layouts: `typedef int __v2si __attribute__((vector_size(8)));`, `typedef short __v4hi __attribute__((vector_size(8)));`, `typedef unsigned char __v8qi __attribute__((vector_size(8)));`, `typedef long long int64_t;`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Key compiler options: `-mvis3b`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
Assembly must contain `fchksm16\t%`. Assembly must contain `pdistn\t%`. Assembly must contain `fmean16\t%`. Assembly must contain `fpadd64\t%`. Assembly must contain `fpsub64\t%`. Primary build flags: `-mvis3b`.
