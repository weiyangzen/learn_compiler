# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/pdist-3.c

## Purpose
This SPARC VIS test checks lowering of `__builtin_vis_pdist` to the `pdist` instruction and, in runtime variants, verifies the accumulated distance result.

## Important APIs/Data Structures
Functions under test: `foo`, `bar`, `main`. Compiler builtins: `__builtin_vis_pdist`. Target intrinsics/macros: `_attribute__()`, `_builtin_vis_pdist()`. Notable typedefs/data layouts: `typedef long long int64_t;`, `typedef unsigned char vec8 __attribute__((vector_size(8)));`. State carriers/global data: `int64_t d = 2;`, `int64_t d = 2;`, `static vec8 a = { 1, 2, 3, 4, 5, 6, 7, 255 };`, `static vec8 b = { 2, 4, 8, 16, 32, 64, 128, 8 };`.

## Control Flow
The core helper loads vector operands, seeds the distance accumulator, and returns the builtin result; runtime variants compare that result against a constant. One variant also passes the builtin result through an additional arithmetic use so GCC must preserve value flow around the instruction.

## Dependencies
Effective-target requirements: `ultrasparc_hw`. Key compiler options: `-mcpu=ultrasparc -mvis -O1`.

## Integration Points
Harness mode: `run `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Primary build flags: `-mcpu=ultrasparc -mvis -O1`. Target gating: `ultrasparc_hw`.
