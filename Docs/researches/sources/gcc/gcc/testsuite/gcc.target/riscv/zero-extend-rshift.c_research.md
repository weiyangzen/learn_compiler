# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zero-extend-rshift.c

## Purpose
This compile-only RISC-V test focuses on zero-extension and narrowing/shift lowering and uses
testsuite directives to verify backend behavior instead of program output.

## Important APIs/Data Structures
Feature-detection macros referenced: __riscv_xlen.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. Visible branching/loop structure includes 3 `if` occurrence(s), 20 `for`
occurrence(s).

## Dependencies
Includes: "extend-shift-helpers.h". Locally shared test dependencies resolve to
sources/gcc/gcc/testsuite/gcc.target/riscv/extend-shift-helpers.h. Build-time gating comes from
directives such as { dg-options "-march=rv32gc" { target { rv32 } } }; { dg-options "-march=rv64gc"
{ target { rv64 } } }; { dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source. Shared local includes tie it to companion testcase
assets: sources/gcc/gcc/testsuite/gcc.target/riscv/extend-shift-helpers.h.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Its validity depends on skip logic
staying aligned with optimizer levels and effective-target predicates.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target { ! riscv_abi_e } } }; { dg-options
"-march=rv32gc" { target { rv32 } } }; { dg-options "-march=rv64gc" { target { rv64 } } }; { dg-
skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } }; { dg-final { scan-assembler-times
"slli\t" 9 { target { rv32 } } } }; { dg-final { scan-assembler-times "srli\t" 26 { target { rv32 }
} } }; { dg-final { scan-assembler-times "slli\t" 36 { target { rv64 } } } }; { dg-final { scan-
assembler-times "srli\t" 54 { target { rv64 } } } }. Shared helper coverage is pulled in via
sources/gcc/gcc/testsuite/gcc.target/riscv/extend-shift-helpers.h.
