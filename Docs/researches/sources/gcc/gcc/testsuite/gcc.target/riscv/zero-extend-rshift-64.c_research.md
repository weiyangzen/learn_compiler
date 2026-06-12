# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zero-extend-rshift-64.c

## Purpose
This compile-only RISC-V test focuses on zero-extension and narrowing/shift lowering and uses
testsuite directives to verify backend behavior instead of program output.

## Important APIs/Data Structures
The file is minimal; its main 'API' surface is the DejaGnu directive block and any target-specific
assembly patterns it requests.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector.

## Dependencies
Includes: "extend-shift-helpers.h". Locally shared test dependencies resolve to
sources/gcc/gcc/testsuite/gcc.target/riscv/extend-shift-helpers.h. Build-time gating comes from
directives such as { dg-require-effective-target rv64 }; { dg-options "-march=rv64gc" }; { dg-skip-
if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz" "-flto" } }.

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
DejaGnu directives present: { dg-do compile { target { ! riscv_abi_e } } }; { dg-require-effective-
target rv64 }; { dg-options "-march=rv64gc" }; { dg-skip-if "" { *-*-* } {"-O0" "-Os" "-Og" "-Oz"
"-flto" } }; { dg-final { scan-assembler "slli\ta\[0-9\],a\[0-9\],34" } }; { dg-final { scan-
assembler "srli\ta\[0-9\],a\[0-9\],48" } }; { dg-final { scan-assembler "srli\ta\[0-9\],a\[0-9\],51"
} }; { dg-final { scan-assembler "slli\ta\[0-9\],a\[0-9\],9" } }. Shared helper coverage is pulled
in via sources/gcc/gcc/testsuite/gcc.target/riscv/extend-shift-helpers.h.
