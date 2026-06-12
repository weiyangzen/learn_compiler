# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zicfilp-call.c

## Purpose
This compile-only RISC-V test focuses on control-flow integrity landing-pad calls and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as _dl_non_dynamic_init.

## Important APIs/Data Structures
Defined functions: _dl_non_dynamic_init. Standalone declarations/prototypes: _dl_find_object_init,
__typeof__. Attributes/annotations affecting codegen: __attribute__.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points
_dl_non_dynamic_init.

## Dependencies
Build-time gating comes from directives such as { dg-options "-O2 -fPIE -march=rv64gc_zicfilp
-mabi=lp64d -fcf-protection=branch" }; { dg-skip-if "" { *-*-* } { "-O0" } }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Its validity depends on skip logic
staying aligned with optimizer levels and effective-target predicates.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target { riscv64*-*-* } } }; { dg-options "-O2 -fPIE
-march=rv64gc_zicfilp -mabi=lp64d -fcf-protection=branch" }; { dg-skip-if "" { *-*-* } { "-O0" } };
{ dg-final { scan-assembler-times "mv\tt2" 1 } }.
