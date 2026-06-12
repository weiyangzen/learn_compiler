# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/vis4misc.c

## Purpose
This SPARC VIS-focused test validates that a builtin or expression maps to the intended VIS/VIS3/VIS4 instruction rather than a slower fallback expansion.

## Important APIs/Data Structures
Functions under test: `test_fpadd8`, `test_fpadds8`, `test_fpaddus8`, `test_fpaddus16`, `test_fpsub8`, `test_fpsubs8`, `test_fpsubus8`, `test_fpsubus16`. Compiler builtins: `__builtin_vis_fpadd8`, `__builtin_vis_fpadds8`, `__builtin_vis_fpaddus16`, `__builtin_vis_fpaddus8`, `__builtin_vis_fpmax16`, `__builtin_vis_fpmax32`, `__builtin_vis_fpmax8`, `__builtin_vis_fpmaxu16`. Target intrinsics/macros: `_attribute__()`, `_builtin_vis_fpadd8()`, `_builtin_vis_fpadds8()`, `_builtin_vis_fpaddus16()`, `_builtin_vis_fpaddus8()`, `_builtin_vis_fpmax16()`, `_builtin_vis_fpmax32()`, `_builtin_vis_fpmax8()`. Notable typedefs/data layouts: `typedef int __v2si __attribute__((vector_size(8)));`, `typedef short __v4hi __attribute__((vector_size(8)));`, `typedef unsigned char __v8qi __attribute__((vector_size(8)));`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Key compiler options: `-mvis4`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
Assembly must contain `fpadd8\t%`. Assembly must contain `fpadds8\t%`. Assembly must contain `fpaddus8\t%`. Assembly must contain `fpaddus16\t%`. Assembly must contain `fpsub8\t%`. Assembly must contain `fpsubs8\t%`. Primary build flags: `-mvis4`.
