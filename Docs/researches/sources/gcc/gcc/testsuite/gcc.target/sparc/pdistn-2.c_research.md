# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/pdistn-2.c

## Purpose
This SPARC VIS3 test checks lowering of `__builtin_vis_pdistn` to the `pdistn` instruction and, where applicable, confirms the optimized tree or runtime result shape.

## Important APIs/Data Structures
Functions under test: `foo`. Compiler builtins: `__builtin_vis_pdistn`. Target intrinsics/macros: `_attribute__()`, `_builtin_vis_pdistn()`. Notable typedefs/data layouts: `typedef unsigned char vec8 __attribute__((vector_size(8)));`.

## Control Flow
The helper forms vector operands and returns the VIS3 pixel-distance result directly. Scan-only variants focus on the instruction or optimized-tree shape, while runtime variants compute and validate the numerical result.

## Dependencies
Key compiler options: `-mcpu=ultrasparc -mvis3 -O1 -fdump-tree-optimized`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
Assembly must not contain `pdistn\t%`. Final directive: `scan-tree-dump "return 473" "optimized"`. Primary build flags: `-mcpu=ultrasparc -mvis3 -O1 -fdump-tree-optimized`.
