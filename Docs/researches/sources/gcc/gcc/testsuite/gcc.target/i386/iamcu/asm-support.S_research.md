# Research: sources/gcc/gcc/testsuite/gcc.target/i386/iamcu/asm-support.S

## Purpose
This assembly file is the IAMCU runtime support layer. It snapshots register state, exports helper entry points, and provides minimal arithmetic or libc-like routines so the C tests can inspect ABI behavior precisely.

## Important APIs/data structures
The important exported symbols are register snapshots such as `eax`, `edx`, and `sret_eax`, the indirect wrappers `snapshot` and `snapshot_ret`, and helper routines like `iamcu_memset` and `iamcu_noprintf`.

## Control flow
Control flow is deliberately low level. The snapshot wrappers first capture live register contents into globals, then tail-call or call through `callthis`, while the remaining helpers expose predictable arithmetic, conversion, and libc-like behavior for the C-side IAMCU tests.

## Dependencies
The file has no meaningful library dependency beyond the compiler, the DejaGnu harness, and the x86 backend options encoded in its directives.

## Integration points
These files integrate as a tightly coupled IAMCU mini-suite: support headers define expectations, `asm-support.S` exposes observation points, and each C file covers one ABI rule.

## Risks
The IAMCU suite is ABI-fragile by design: register names, packing rules, structure classification, varargs behavior, and support-wrapper assumptions must all stay aligned. A change in either compiler lowering or the hand-written support layer can cause misleading failures.

## Test/build signals
This file carries no local `dg-*` directives; its build signal comes from being compiled or linked as part of the IAMCU sub-suite that exercises the support layer together with the C tests.
