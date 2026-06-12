# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access-2.c

## Purpose
This compile-only testcase studies how `access(read_write, ...)` interacts with VLA parameter bounds and redeclarations. It ensures GCC distinguishes between the implicit bound designation of `int[n]` syntax and explicit `access` size arguments.

## Important APIs/Data Structures
- `Macro `RW(...)` for `access (read_write, ...)`.`
- `Function declarations mixing attribute annotations with fixed, ordinary, and variable-length array parameters.`
- `Type alias `G1` and redeclaration cases that carry note/warning expectations.`

## Control Flow
The file declares a series of functions `f1` through `f14_x` plus `g1`, varying whether the array bound is explicit, omitted, or attached through the attribute. The harness matches warnings and notes that describe missing, conflicting, or redundant bound designations.

## Dependencies
Important harness options: `dg-options "-Wall" `.

## Integration Points
It connects attribute metadata with parameter declarator analysis, especially GCC's internal representation of VLA bounds and attribute operands. The opening source comment frames the testcase as: PR 50584 - No warning for passing small array to C99 static array declarator Exercise interaction between explicit attribute access and VLA parameters. { dg-do compile } { dg-options "-Wall" }.

## Risks
This is a front-end corner case with lots of redeclaration state. Small changes in how GCC records VLA bounds or prints caret locations can change the expected output.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 7 expected warning annotation(s).
