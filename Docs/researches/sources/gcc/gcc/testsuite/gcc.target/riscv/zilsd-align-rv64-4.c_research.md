# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zilsd-align-rv64-4.c

## Purpose
This compile-only RISC-V test focuses on aligned load/store pair selection for Zilsd and uses
testsuite directives to verify backend behavior instead of program output.

## Important APIs/Data Structures
File-scope state or declarations include int i.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv64gc -mabi=lp64d" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
Compile-only coverage can miss runtime miscompiles or ABI breakage if assembly shape still matches
the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv64gc -mabi=lp64d" }; { dg-
additional-options "-mzilsd-strict-align -mno-strict-align" }.
