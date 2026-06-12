# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/atomic-inst-ldlogic.c

## Purpose
This file expands a large family of atomic builtins and then checks that AArch64 LSE instructions are emitted instead of LL/SC loops or explicit barriers. Each variant targets a different operation family: compare-exchange, add/sub, logical ops, or swap.

## Important APIs/Data Structures
Important items are the operation-defining macros local to the file, the shared include `atomic-inst-ops.inc`, and the generated wrappers that exercise many memory orders and operand widths. Directly visible local helpers include macro-generated functions only. Headers/templates referenced: `"atomic-inst-ops.inc"`. Key macros: `TEST`; `LOAD_OR`; `LOAD_OR_NORETURN`; `LOAD_AND`; `LOAD_AND_NORETURN`; `LOAD_XOR`; `LOAD_XOR_NORETURN`; `OR_LOAD`; `OR_LOAD_NORETURN`; `AND_LOAD`. Notable builtin/intrinsic calls: `__atomic_fetch_or`; `__atomic_fetch_and`; `__atomic_fetch_xor`; `__atomic_or_fetch`; `__atomic_and_fetch`; `__atomic_xor_fetch`.

## Control Flow
The file defines one macro per atomic primitive, selects `TEST_ONE` or `TEST_TWO`, includes the shared macro template, and lets the preprocessor instantiate many wrapper functions. Compilation succeeds only if the backend emits the exact instruction family counts requested by the `dg-final` scans and avoids fallback sequences like `ldaxr`/`stlxr` or `dmb`.

## Dependencies
Dependencies are the AArch64 LSE extension, the shared `atomic-inst-ops.inc` template, and the `-march=armv8-a+lse` options embedded in the file directives. Local integration files named by this source: `atomic-inst-ops.inc`.

## Integration Points
These tests integrate with atomic builtin expansion, memory-model lowering, and the target hook that chooses between LSE single-instruction forms and LL/SC loops.

## Risks
Instruction-count tests are sensitive to any change in how many wrappers the macro template emits. Because the code is mostly generated, tracing one mismatched count back to a specific case can be tedious.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O2 -march=armv8-a+lse" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "ldsetb\t" 8 } } */`; `/* { dg-final { scan-assembler-times "ldsetab\t" 16 } } */`; `/* { dg-final { scan-assembler-times "ldsetlb\t" 8 } } */`; `/* { dg-final { scan-assembler-times "ldsetalb\t" 16 } } */`; `/* { dg-final { scan-assembler-times "ldseth\t" 8 } } */`; `/* { dg-final { scan-assembler-times "ldsetah\t" 16 } } */`.
