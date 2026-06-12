# Research: sources/gcc/gcc/testsuite/gcc.target/i386/rao-helper.h

## Purpose
This file is a GCC `gcc.target/i386` shared runtime harness for RAO-INT tests. It is consumed in `compile (implicit)` mode, so success is driven by compiler diagnostics and/or emitted assembly. The reproducer centers on target-specific entry points `__builtin_cpu_supports`.

## Important APIs/Data Structures
- Primary defined functions: `launch_threads`, `wait`, `do_test`.
- Target-specific APIs/builtins: `__builtin_cpu_supports`.
- Data structures/state: globals/macros-backed state `state_t`, `threads`, `thread_state`, `num_threads`; macros `DO_TEST`.
- ABI/target annotations: attributes `noinline`.

## Control Flow
`main` is the entry point and drives the test scenario directly. Execution is gated on runtime CPU feature detection before dispatching the interesting helper so unsupported hosts skip silently. Notable control constructs include `for`, which matters because the regression is exercised through that path rather than through a large program skeleton.

## Dependencies
- Headers: `immintrin.h`, `stdint.h`, `pthread.h`, `string.h`, `stdio.h`, `cpuid.h`.
- Harness/compiler dependencies: standard `gcc.target/i386` DejaGnu execution with no extra effective-target gates recorded in this file.
- Runtime/platform hooks: `POSIX threads`, `host CPUID feature discovery`.

## Integration Points
- The file plugs into the `gcc.target/i386` DejaGnu matrix and therefore exercises GCC front-end parsing, target-option propagation, and i386 back-end lowering for this narrow reproducer.
- Helper/header integration: it depends on adjacent suite headers `cpuid.h` rather than standing alone.
- As a header fragment, it is intended to be included by neighboring tests; standalone compilation is not its primary integration path.

## Risks
- Runtime variants depend on host/platform capabilities and correct gating; a missing effective-target or CPUID check could turn an intended skip into a spurious failure.
- Header-style tests are coupled to their includers and macro contracts, so mismatched surrounding scaffolding can hide whether the helper itself is correct.

## Test/Build Signals
- `dg-do`: not stated in-file, so the includer or default harness behavior determines execution.
- Expected diagnostics: none; success is driven by compilation, execution, or assembler scanning rather than a forced message.
- Assembler expectations: no explicit scan pattern in this file.
- Runtime/build signals: skips or gates on CPU feature discovery; spawns worker threads as part of the runtime stress pattern
