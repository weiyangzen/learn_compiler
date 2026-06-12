# Research: sources/gcc/gcc/testsuite/gcc.target/i386/raoint-aand-2.c

## Purpose
This file is a GCC `gcc.target/i386` RAO-INT intrinsic test. It is executed by DejaGnu in `run { target { *-*-linux* && { ! ia32` mode so correctness is checked at runtime. The reproducer centers on target-specific entry points `_aand_i64`.

## Important APIs/Data Structures
- Primary defined functions: `threads_worker`, `rao_test`.
- Target-specific APIs/builtins: `_aand_i64`.
- Data structures/state: globals/macros-backed state `shared_val`, `expected_val`.
- ABI/target annotations: behavior is mostly controlled from DejaGnu options rather than in-source attributes/pragmas.

## Control Flow
Control flow is intentionally shallow: the defined helper(s) isolate the exact expression, builtin call, or ABI boundary that should trigger the target-specific behavior. Notable control constructs include `for`, which matters because the regression is exercised through that path rather than through a large program skeleton. Runtime variants terminate with `abort`/`__builtin_abort` when the computed result or host-side side effect deviates from the expected invariant.

## Dependencies
- Headers: `rao-helper.h`.
- Harness/compiler dependencies: target options `-pthread -O2 -mraoint`; effective-target gates `raoint`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.
- Helper/header integration: it depends on adjacent suite headers `rao-helper.h` rather than standing alone.

## Risks
- The main risk is silent drift in the exact optimization/backend condition the file was written to pin down, because the source is intentionally minimal.

## Test/Build Signals
- `dg-do`: run { target { *-*-linux* && { ! ia32
- `dg-options`: `-pthread -O2 -mraoint`
- Effective-target requirements: `raoint`
- Expected diagnostics: none; success is driven by compilation, execution, or assembler scanning rather than a forced message.
- Assembler expectations: no explicit scan pattern in this file.
- Runtime/build signals: uses `abort`/`__builtin_abort` as the failure oracle
