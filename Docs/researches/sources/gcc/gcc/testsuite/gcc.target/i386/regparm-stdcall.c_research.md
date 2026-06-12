# Research: sources/gcc/gcc/testsuite/gcc.target/i386/regparm-stdcall.c

## Purpose
This file is a GCC `gcc.target/i386` `regparm` calling-convention diagnostic test. It is executed by DejaGnu in `run` mode so correctness is checked at runtime. The reproducer is intentionally small and concentrates the regression trigger inside `foo`, `main`.

## Important APIs/Data Structures
- Primary defined functions: `foo`, `main`.
- Data structures/state: no nontrivial user-defined data structure; the test mostly relies on scalar locals and compiler metadata.
- ABI/target annotations: attributes `regparm(2), stdcall`.

## Control Flow
`main` is the entry point and drives the test scenario directly. Runtime variants terminate with `abort`/`__builtin_abort` when the computed result or host-side side effect deviates from the expected invariant.

## Dependencies
- Headers: none explicitly included; the test relies on builtins, scalar C syntax, and DejaGnu directives.
- Harness/compiler dependencies: effective-target gates `ia32`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.

## Risks
- The main risk is silent drift in the exact optimization/backend condition the file was written to pin down, because the source is intentionally minimal.

## Test/Build Signals
- `dg-do`: run
- Effective-target requirements: `ia32`
- Expected diagnostics: none; success is driven by compilation, execution, or assembler scanning rather than a forced message.
- Assembler expectations: no explicit scan pattern in this file.
- Runtime/build signals: uses `abort`/`__builtin_abort` as the failure oracle
