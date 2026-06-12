# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/pdist.c

## Purpose
This SPARC VIS test checks lowering of `__builtin_vis_pdist` to the `pdist` instruction and, in runtime variants, verifies the accumulated distance result.

## Important APIs/Data Structures
Functions under test: `foo`, `bar`, `baz`. Compiler builtins: `__builtin_vis_pdist`. Target intrinsics/macros: `_attribute__()`, `_builtin_vis_pdist()`. Notable typedefs/data layouts: `typedef long long int64_t;`, `typedef unsigned char vec8 __attribute__((vector_size(8)));`. State carriers/global data: `int64_t d = 0;`, `int64_t d = 0;`.

## Control Flow
The core helper loads vector operands, seeds the distance accumulator, and returns the builtin result; runtime variants compare that result against a constant. One variant also passes the builtin result through an additional arithmetic use so GCC must preserve value flow around the instruction.

## Dependencies
Key compiler options: `-mcpu=ultrasparc -mvis`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
`pdist\t%` must appear 3 time(s). Primary build flags: `-mcpu=ultrasparc -mvis`.
