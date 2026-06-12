# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zi-ext.c

## Purpose
This compile-only RISC-V test focuses on Zicond or integer-extension feature gating and uses
testsuite directives to verify backend behavior instead of program output. The source drives the
backend through helper routines such as foo.

## Important APIs/Data Structures
Defined functions: foo. Feature-detection macros referenced: __riscv_zic64b, __riscv_ziccamoa,
__riscv_ziccif, __riscv_zicclsm, __riscv_ziccrse.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points foo.
Return statements appear 1 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options
"-march=rv64gc_zic64b_ziccamoa_ziccif_zicclsm_ziccrse" { target { rv64 } } }; { dg-options
"-march=rv32gc_zic64b_ziccamoa_ziccif_zicclsm_ziccrse" { target { rv32 } } }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
Compile-only coverage can miss runtime miscompiles or ABI breakage if assembly shape still matches
the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target { ! riscv_abi_e } } }; { dg-options
"-march=rv64gc_zic64b_ziccamoa_ziccif_zicclsm_ziccrse" { target { rv64 } } }; { dg-options
"-march=rv32gc_zic64b_ziccamoa_ziccif_zicclsm_ziccrse" { target { rv32 } } }. Preprocessor `#error`
lines act as compile-time assertions about target feature macros.
