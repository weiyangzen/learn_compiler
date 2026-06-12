# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/vec-init-2.inc

## Purpose
This helper include provides the executable test body for the `vec-init-2` SPARC vector-initialization family; wrapper `.c` files compile and run it under different VIS-capable CPUs.

## Important APIs/Data Structures
Functions under test: `compare64`, `compare32`, `main`. Target intrinsics/macros: `_attribute__()`, `_vector_size__()`. Notable typedefs/data layouts: `typedef short __v2hi __attribute__ ((__vector_size__ (4)));`, `typedef short __v4hi __attribute__ ((__vector_size__ (8)));`. State carriers/global data: `unsigned short a16 = 0x3344;`, `unsigned short b16 = 0x5566;`, `unsigned short c16 = 0x7788;`, `unsigned short d16 = 0x9911;`.

## Control Flow
The include defines helper comparators, a small set of vector-construction subtests, and `main()`, which invokes each subtest with constant lane values and aborts on any byte-for-byte mismatch. Wrapper files contribute only target options and hardware requirements.

## Dependencies
There are no explicit headers or harness requirements beyond the default target compiler configuration for this test.

## Integration Points
Harness mode is implicit; the file is consumed as a normal testsuite source or helper include without its own `dg-do` directive. Integration point: this include is not useful on its own; it is compiled only through wrapper translation units that provide target selection directives.

## Risks
Because this file is a shared include, editing it affects three wrapper variants at once and can blur whether a failure comes from semantics or a specific VIS level.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. This helper is validated only when one of the wrapper translation units includes it and runs its `main()` routine.
