# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zvksc-1.c

## Purpose
This compile-only RISC-V test focuses on vector crypto feature macro exposure and uses testsuite
directives to verify backend behavior instead of program output. The source drives the backend
through helper routines such as foo.

## Important APIs/Data Structures
Defined functions: foo. Feature-detection macros referenced: __riscv_zvksc, __riscv_zvks,
__riscv_zvksed, __riscv_zvksh, __riscv_zvkb, __riscv_zvkt, __riscv_zvbc.

## Control Flow
There is no harness-driven runtime path; control flow exists only to shape GCC's optimizer and
instruction selector. The translation unit defines 1 function(s), with prominent entry points foo.
Return statements appear 1 time(s), which is typical for concise backend probes.

## Dependencies
Build-time gating comes from directives such as { dg-options
"-march=rv64gc_zvksed_zvksh_zvkb_zvkt_zvbc" { target { rv64 } } }; { dg-options
"-march=rv32gc_zvksed_zvksh_zvkb_zvkt_zvbc" { target { rv32 } } }.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
Compile-only coverage can miss runtime miscompiles or ABI breakage if assembly shape still matches
the expected regex.

## Test/Build Signals
DejaGnu directives present: { dg-do compile { target { ! riscv_abi_e } } }; { dg-options
"-march=rv64gc_zvksed_zvksh_zvkb_zvkt_zvbc" { target { rv64 } } }; { dg-options
"-march=rv32gc_zvksed_zvksh_zvkb_zvkt_zvbc" { target { rv32 } } }. Preprocessor `#error` lines act
as compile-time assertions about target feature macros.
