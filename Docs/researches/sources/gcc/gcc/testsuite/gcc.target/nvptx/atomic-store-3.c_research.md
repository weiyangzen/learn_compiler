# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/atomic-store-3.c

## Purpose
Test the atomic store expansion, global state space. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Important types or tagged objects: `memmodel`. File-scope state under observation: `unsigned int u32`; `unsigned long long int u64`. Builtin or runtime touchpoints: `__atomic_store_n`. Representative backend artifacts include `st.global.u32`, `st.global.u64`, `membar.sys`.

## Control Flow
`main` emits atomic builtins whose exact opcode or address-space selection is part of the test contract.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-long-long -misa=sm_30" }`. Atomic tests rely on the backend recognizing the requested memory model and address space without a user-level shim.

## Integration Points
The file plugs directly into the NVPTX backend path for atomic operation lowering. Success is judged through assembler-visible patterns such as `st.global.u32`, `st.global.u64`, `membar.sys` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-long-long -misa=sm_30" }. Final checks: `{ dg-final { scan-assembler-times "st.global.u32" 1 } }`, `{ dg-final { scan-assembler-times "st.global.u64" 1 } }`, `{ dg-final { scan-assembler-times "membar.sys" 4 } }`.
