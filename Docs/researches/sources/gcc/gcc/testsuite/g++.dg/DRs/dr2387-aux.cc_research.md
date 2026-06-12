# Research: sources/gcc/gcc/testsuite/g++.dg/DRs/dr2387-aux.cc

## Purpose
This file contributes GCC testsuite coverage for core language defect-report conformance. It belongs to the `dr2387-aux` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `DR 2387`.

## Important APIs/data structures
- Defined routines: main.

## Control flow
Execution starts from main when the harness compiles, runs, or imports this file. Visible control constructs include 1 if.

## Dependencies
Compiler builtins referenced directly: __builtin_abort.

## Integration points
The test contract is encoded inline in `dr2387-aux.cc` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Direct builtin use couples the testcase to exact front-end lowering and builtin semantics rather than just source-level behavior.

## Test/build signals
Build/test signals visible in the file: 25 source lines, 1 function bodies.
