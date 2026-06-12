# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/atomic_fetch-1.c

## Purpose
Test the nvptx atomic instructions for __atomic_fetch_OP for SM_35 targets. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Important types or tagged objects: `memmodel`. File-scope state under observation: `unsigned long long int *p64`; `unsigned int *p32`; `unsigned long long int g64`; `unsigned int g32`; `unsigned long long int v64`; `unsigned int v32`. Builtin or runtime touchpoints: `__atomic_fetch_OP`, `__atomic_fetch_add`, `__atomic_fetch_and`, `__atomic_fetch_or`, `__atomic_fetch_xor`. Attributes explicitly exercised include `shared`. Representative backend artifacts include `atom.add.u64`, `atom.and.b64`, `atom.or.b64`, `atom.xor.b64`.

## Control Flow
`main` emits atomic builtins whose exact opcode or address-space selection is part of the test contract.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O2 -misa=sm_35" }`. Atomic tests rely on the backend recognizing the requested memory model and address space without a user-level shim.

## Integration Points
The file plugs directly into the NVPTX backend path for atomic operation lowering. Success is judged through assembler-visible patterns such as `atom.add.u64`, `atom.and.b64`, `atom.or.b64` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-O2 -misa=sm_35" }. Final checks: `{ dg-final { scan-assembler-times "atom.add.u64" 1 } }`, `{ dg-final { scan-assembler-times "atom.and.b64" 1 } }`, `{ dg-final { scan-assembler-times "atom.or.b64" 1 } }`, `{ dg-final { scan-assembler-times "atom.xor.b64" 1 } }`, `{ dg-final { scan-assembler-times "atom.add.u32" 1 } }`, `{ dg-final { scan-assembler-times "atom.and.b32" 1 } }`, `{ dg-final { scan-assembler-times "atom.or.b32" 1 } }`, `{ dg-final { scan-assembler-times "atom.xor.b32" 1 } }`.
