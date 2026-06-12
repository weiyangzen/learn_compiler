# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/setcc-1.c

## Purpose
This SPARC condition-code test exercises boolean compare lowering and verifies that GCC chooses the expected compare-plus-carry/subtract instruction sequence for the selected ISA options.

## Important APIs/Data Structures
Functions under test: `neq`, `eq`, `lt`, `leq`, `geq`, `gt`. State carriers/global data: `return a != b;`, `return a == b;`, `return a <= b;`, `return a >= b;`.

## Control Flow
Each function computes a relational or equality test and returns the resulting integer boolean. The bodies are intentionally one-expression or near one-expression shapes so scan directives can tie a source predicate directly to the selected compare/carry/subtract sequence.

## Dependencies
Key compiler options: `-O1`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
`xor\t%` must appear 2 time(s). `addx\t%` must appear 3 time(s). `subx\t%` must appear 3 time(s). `cmp\t%` must appear 6 time(s). Primary build flags: `-O1`.
