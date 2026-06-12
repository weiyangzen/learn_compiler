# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zicond_ifcvt_opt.c

## Purpose
This compile-only RISC-V test focuses on branchless conditional-zero lowering with Zicond and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as test_ADD_ceqz, test_ADD_ceqz_x, test_ADD_nez,
test_ADD_nez_x.

## Important APIs/Data Structures
Defined functions: test_ADD_ceqz, test_ADD_ceqz_x, test_ADD_nez, test_ADD_nez_x, test_ADD_nez_2,
test_ADD_nez_x_2, test_ADD_eqz_2, test_ADD_eqz_x_2. File-scope state or declarations include x = y +
z, x = y, x = x + z, x = y - z.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 77 function(s), with prominent entry points
test_ADD_ceqz, test_ADD_ceqz_x, test_ADD_nez, test_ADD_nez_x, test_ADD_nez_2. Visible branching/loop
structure includes 77 `if` occurrence(s). Return statements appear 77 time(s), which is typical for
concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options "-march=rv64gc_zbb_zicond -mabi=lp64d
-O2 " }; { dg-skip-if "" { *-*-* } {"-O0" "-O1" "-Os" "-Og" "-O3" "-Oz" "-flto"} }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
The test is brittle against harmless instruction spelling changes, scheduler differences, or
optimizer rewrites that preserve semantics. Compile-only coverage can miss runtime miscompiles or
ABI breakage if assembly shape still matches the expected regex. Its validity depends on skip logic
staying aligned with optimizer levels and effective-target predicates.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-march=rv64gc_zbb_zicond -mabi=lp64d
-O2 " }; { dg-skip-if "" { *-*-* } {"-O0" "-O1" "-Os" "-Og" "-O3" "-Oz" "-flto"} }; { dg-final {
scan-assembler-times {czero\.eqz} 41 } }; { dg-final { scan-assembler-times {czero\.nez} 36 } }.
