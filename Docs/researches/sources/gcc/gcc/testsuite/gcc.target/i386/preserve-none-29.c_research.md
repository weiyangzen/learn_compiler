# Research: sources/gcc/gcc/testsuite/gcc.target/i386/preserve-none-29.c

## Purpose
This file is a GCC `gcc.target/i386` ABI and attribute-semantics test for `preserve_none` and related calling-convention attributes. It is executed by DejaGnu in `run { target { *-*-linux* && { ! ia32` mode so correctness is checked at runtime. The reproducer is intentionally small and concentrates the regression trigger inside `entry`, `main`.

## Important APIs/Data Structures
- Primary defined functions: `entry`, `main`.
- Data structures/state: no nontrivial user-defined data structure; the test mostly relies on scalar locals and compiler metadata.
- ABI/target annotations: attributes `preserve_none, weak`, `no_callee_saved_registers, weak`.

## Control Flow
`main` is the entry point and drives the test scenario directly. Variadic argument setup/consumption is part of the reproducer, so argument classification and calling convention rules are under test. Runtime variants terminate with `abort`/`__builtin_abort` when the computed result or host-side side effect deviates from the expected invariant.

## Dependencies
- Headers: `stdarg.h`, `stdlib.h`.
- Harness/compiler dependencies: target options `-O2 -fno-pic -mtune=generic -msse2 -mno-apxf -mtune-ctrl=prologue_using_move,epilogue_using_move`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.

## Risks
- The main risk is silent drift in the exact optimization/backend condition the file was written to pin down, because the source is intentionally minimal.

## Test/Build Signals
- `dg-do`: run { target { *-*-linux* && { ! ia32
- `dg-options`: `-O2 -fno-pic -mtune=generic -msse2 -mno-apxf -mtune-ctrl=prologue_using_move,epilogue_using_move`
- Expected diagnostics: none; success is driven by compilation, execution, or assembler scanning rather than a forced message.
- Assembler expectations: no explicit scan pattern in this file.
- Runtime/build signals: uses `abort`/`__builtin_abort` as the failure oracle
