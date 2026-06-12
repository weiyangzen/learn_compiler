# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/atomic-inst-cas.c

## Purpose
This file expands a large family of atomic builtins and then checks that AArch64 LSE instructions are emitted instead of LL/SC loops or explicit barriers. Each variant targets a different operation family: compare-exchange, add/sub, logical ops, or swap.

## Important APIs/Data Structures
Important items are the operation-defining macros local to the file, the shared include `atomic-inst-ops.inc`, and the generated wrappers that exercise many memory orders and operand widths. Directly visible local helpers include macro-generated functions only. Headers/templates referenced: `"atomic-inst-ops.inc"`. Key macros: `TEST`; `CAS_ATOMIC`; `CAS_ATOMIC_NORETURN`. Notable builtin/intrinsic calls: `__atomic_compare_exchange_n`.

## Control Flow
The file defines one macro per atomic primitive, selects `TEST_ONE` or `TEST_TWO`, includes the shared macro template, and lets the preprocessor instantiate many wrapper functions. Compilation succeeds only if the backend emits the exact instruction family counts requested by the `dg-final` scans and avoids fallback sequences like `ldaxr`/`stlxr` or `dmb`.

## Dependencies
Dependencies are the AArch64 LSE extension, the shared `atomic-inst-ops.inc` template, and the `-march=armv8-a+lse` options embedded in the file directives. Local integration files named by this source: `atomic-inst-ops.inc`.

## Integration Points
These tests integrate with atomic builtin expansion, memory-model lowering, and the target hook that chooses between LSE single-instruction forms and LL/SC loops.

## Risks
Instruction-count tests are sensitive to any change in how many wrappers the macro template emits. Because the code is mostly generated, tracing one mismatched count back to a specific case can be tedious.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O2 -march=armv8-a+lse -Wno-invalid-memory-model" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "casb\t" 4} } */`; `/* { dg-final { scan-assembler-times "casab\t" 20} } */`; `/* { dg-final { scan-assembler-times "caslb\t" 4} } */`; `/* { dg-final { scan-assembler-times "casalb\t" 36} } */`; `/* { dg-final { scan-assembler-times "cash\t" 4} } */`; `/* { dg-final { scan-assembler-times "casah\t" 20} } */`.
