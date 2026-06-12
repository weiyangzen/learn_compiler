# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/setcc-9.c

## Purpose
This SPARC condition-code test exercises boolean compare lowering and verifies that GCC chooses the expected compare-plus-carry/subtract instruction sequence for the selected ISA options.

## Important APIs/Data Structures
Functions under test: `foo2`, `foo4`.

## Control Flow
Each function computes a relational or equality test and returns the resulting integer boolean. The bodies are intentionally one-expression or near one-expression shapes so scan directives can tie a source predicate directly to the selected compare/carry/subtract sequence.

## Dependencies
Effective-target requirements: `lp64`. Key compiler options: `-O1 -msubxc`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
`subxc\t%` must appear 2 time(s). `cmp\t%` must appear 2 time(s). Assembly must not contain `sub\t%`. Primary build flags: `-O1 -msubxc`. Target gating: `lp64`.
