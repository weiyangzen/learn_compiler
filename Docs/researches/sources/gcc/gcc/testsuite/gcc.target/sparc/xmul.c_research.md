# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/xmul.c

## Purpose
This SPARC VIS-focused test validates that a builtin or expression maps to the intended VIS/VIS3/VIS4 instruction rather than a slower fallback expansion.

## Important APIs/Data Structures
Functions under test: `test_umulxhi`, `test_xmulx`, `test_xmulxhi`. Compiler builtins: `__builtin_vis_umulxhi`, `__builtin_vis_xmulx`, `__builtin_vis_xmulxhi`. Target intrinsics/macros: `_builtin_vis_umulxhi()`, `_builtin_vis_xmulx()`, `_builtin_vis_xmulxhi()`. Notable typedefs/data layouts: `typedef long long int64_t;`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Key compiler options: `-mvis3`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
Assembly must contain `umulxhi\t%`. Assembly must contain `xmulx\t%`. Assembly must contain `xmulxhi\t%`. Primary build flags: `-mvis3`.
