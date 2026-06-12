# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/wrgsr.c

## Purpose
This SPARC VIS-focused test validates that a builtin or expression maps to the intended VIS/VIS3/VIS4 instruction rather than a slower fallback expansion.

## Important APIs/Data Structures
Functions under test: `set_gsr`, `set_gsr2`. Compiler builtins: `__builtin_vis_write_gsr`. Target intrinsics/macros: `_builtin_vis_write_gsr()`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Key compiler options: `-O -mcpu=ultrasparc -mvis`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
Assembly must contain `wr\t%g0, 16, %gsr`. Assembly must contain `wr\t%g0, %`. Primary build flags: `-O -mcpu=ultrasparc -mvis`.
