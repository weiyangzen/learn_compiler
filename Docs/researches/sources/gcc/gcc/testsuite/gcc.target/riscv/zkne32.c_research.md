# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zkne32.c

## Purpose
This negative compile-only RISC-V test validates diagnostics around vector/scalar crypto feature
macro exposure; success means GCC rejects the translation unit with the expected error. The source
drives the backend through helper routines such as foo1, foo2, foo3, foo4.

## Important APIs/Data Structures
Defined functions: foo1, foo2, foo3, foo4, foo5, foo6. Standalone declarations/prototypes:
__builtin_riscv_aes32esi, __builtin_riscv_aes32esmi. Target or libc/compiler builtins used here
include __builtin_riscv_aes32esi, __builtin_riscv_aes32esmi.

## Control Flow
Compilation is expected to stop before execution, so any control flow only exists to trigger the
targeted parser, semantic, or backend path. The translation unit defines 6 function(s), with
prominent entry points foo1, foo2, foo3, foo4, foo5. Return statements appear 6 time(s), which is
typical for concise backend probes.

## Dependencies
Includes: <stdint-gcc.h>. Build-time gating comes from directives such as { dg-options "-O2
-march=rv32gc_zkne -mabi=ilp32d" }; { dg-skip-if "" { *-*-* } { "-g" "-flto"} }. Successful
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
DejaGnu directives present: { dg-do compile }; { dg-options "-O2 -march=rv32gc_zkne -mabi=ilp32d" };
{ dg-skip-if "" { *-*-* } { "-g" "-flto"} }; return __builtin_riscv_aes32esi(rs1, rs2, bs); /* { dg-
error "invalid argument to built-in function" }; return __builtin_riscv_aes32esmi(rs1, rs2, bs); /*
{ dg-error "invalid argument to built-in function" }; return __builtin_riscv_aes32esi(rs1, rs2, -1);
/* { dg-error "invalid argument to built-in function" }; return __builtin_riscv_aes32esmi(rs1, rs2,
-1); /* { dg-error "invalid argument to built-in function" }; return __builtin_riscv_aes32esi(rs1,
rs2, 4); /* { dg-error "invalid argument to built-in function" }. Expected diagnostics are part of
the pass criterion, making message stability relevant.
