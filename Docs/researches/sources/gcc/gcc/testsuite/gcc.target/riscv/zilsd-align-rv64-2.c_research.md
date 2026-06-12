# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zilsd-align-rv64-2.c

## Purpose
This negative compile-only RISC-V test validates diagnostics around aligned load/store pair
selection for Zilsd; success means GCC rejects the translation unit with the expected error.

## Important APIs/Data Structures
File-scope state or declarations include int i.

## Control Flow
Compilation is expected to stop before execution, so any control flow only exists to trigger the
targeted parser, semantic, or backend path.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv64gc -mabi=lp64d -mzilsd-
strict-align" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The main risk is accidental overfitting to one backend implementation detail while broader target
semantics evolve.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv64gc -mabi=lp64d -mzilsd-
strict-align" }; { dg-error "only supported for RV32" "" { target *-*-* } 0 }. Expected diagnostics
are part of the pass criterion, making message stability relevant.
