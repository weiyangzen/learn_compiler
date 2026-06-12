# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zero-extend-3.c

## Purpose
This compile-only RISC-V test focuses on zero-extension and narrowing/shift lowering and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as c.

## Important APIs/Data Structures
Defined functions: c. Standalone declarations/prototypes: e. File-scope state or declarations
include int d = a, d = b.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points c.
Visible branching/loop structure includes 1 `if` occurrence(s). Return statements appear 1 time(s),
which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv64gc -mabi=lp64" }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target { riscv64*-*-* } } }; { dg-options
"-march=rv64gc -mabi=lp64" }; { dg-final { scan-assembler-times {\msext\.w\M} 0 } }.
