# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zknd64.c

## Purpose
This negative compile-only RISC-V test validates diagnostics around vector/scalar crypto feature
macro exposure; success means GCC rejects the translation unit with the expected error. The source
drives the backend through helper routines such as foo3, foo3a, foo3b.

## Important APIs/Data Structures
Defined functions: foo3, foo3a, foo3b. Standalone declarations/prototypes:
__builtin_riscv_aes64ks1i. Target or libc/compiler builtins used here include
__builtin_riscv_aes64ks1i.

## Control Flow
Compilation is expected to stop before execution, so any control flow only exists to trigger the
targeted parser, semantic, or backend path. The translation unit defines 3 function(s), with
prominent entry points foo3, foo3a, foo3b. Return statements appear 3 time(s), which is typical for
concise backend probes.

## Dependencies
Includes: <stdint-gcc.h>. Build-time gating comes from directives such as { dg-options "-O2
-march=rv64gc_zknd -mabi=lp64" }; { dg-skip-if "" { *-*-* } { "-g" "-flto"} }. Successful
compilation also depends on the backend exposing the referenced builtin entry points and target
feature sets.

## Integration Points
The file integrates with GCC's DejaGnu-driven testsuite for the RISC-V backend and relies on target
command-line options embedded in the source.

## Risks
Its validity depends on skip logic staying aligned with optimizer levels and effective-target
predicates. Backend builtin renaming or altered expansion semantics would invalidate the intended
coverage quickly.

## Test/Build Signals
DejaGnu directives present: { dg-do compile }; { dg-options "-O2 -march=rv64gc_zknd -mabi=lp64" }; {
dg-skip-if "" { *-*-* } { "-g" "-flto"} }; return __builtin_riscv_aes64ks1i(rs1,rnum); /* { dg-error
"invalid argument to built-in function" }; return __builtin_riscv_aes64ks1i(rs1,-1); /* { dg-error
"invalid argument to built-in function" }; return __builtin_riscv_aes64ks1i(rs1,11); /* { dg-error
"invalid argument to built-in function" }. Expected diagnostics are part of the pass criterion,
making message stability relevant.
