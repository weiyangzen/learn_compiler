# Research: sources/gcc/gcc/testsuite/gcc.target/mips/wrap-delay.c

## Purpose
GCC was generating an ICE with the above options and -Os because it was putting the save of $31 in two annulled delay slots but there was only one restore since only one of the two saves could be executed. This was correct code but it confused dwarf2cfi and caused it to ICE when using the -g option. The active entry points are `d_make_empty`.

## Important APIs/Data Structures
Defined functions: `d_make_empty`. Important types or tagged objects: `demangle_component_type`, `demangle_component`, `d_info`.

## Control Flow
`d_make_empty` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-g -mframe-header-opt -mbranch-likely" }`.

## Integration Points
The file plugs directly into the MIPS backend path for delay-slot and debug-info regression coverage.

## Risks
The test is narrow by design and may not detect regressions outside the specific backend decision point it exercises.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-g -mframe-header-opt -mbranch-likely" }.
