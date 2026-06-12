# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-op-6.c

## Purpose
This compile-only regression test makes sure GCC does not warn that the value of certain `__atomic` operations is computed and unused. It specifically covers the case where the operand type is a pointer and the builtin result is intentionally ignored.

## Important APIs/Data Structures
- ``foo` calls `__atomic_fetch_add` and `__atomic_add_fetch` on a pointer operand.`
- `Two `dg-bogus` annotations guard against spurious `-Wall -Wextra` diagnostics.`

## Control Flow
Compilation is the whole test. `foo` emits two builtin calls and the harness succeeds only if the compiler produces no matching warning at those lines.

## Dependencies
Important harness options: `dg-options "-Wall -Wextra" `.

## Integration Points
It sits at the boundary between builtin semantic analysis and warning generation, especially the unused-value logic used by `-Wall -Wextra`. The opening source comment frames the testcase as: Test we don't generate bogus warnings..

## Risks
Any change in warning classification or pointer-builtin typing could reintroduce a false positive. Because the check is message-based, warning text churn can also require testcase maintenance.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 2 bogus-warning guard(s).
