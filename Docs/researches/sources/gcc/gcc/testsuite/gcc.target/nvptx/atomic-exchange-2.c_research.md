# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/atomic-exchange-2.c

## Purpose
Test the atomic exchange expansion, global state space. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Important types or tagged objects: `memmodel`. File-scope state under observation: `unsigned char u8`; `unsigned short u16`; `unsigned int u32`; `unsigned long long int u64`. Builtin or runtime touchpoints: `__atomic_exchange_n`, `__atomic_exchange_1`, `__atomic_exchange_2`. Representative backend artifacts include `(?n)call .* __atomic_exchange_1`, `(?n)call .* __atomic_exchange_2`, `atom.global.exch.b32`, `atom.global.exch.b64`.

## Control Flow
`main` emits atomic builtins whose exact opcode or address-space selection is part of the test contract.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-Wno-long-long" }`. Atomic tests rely on the backend recognizing the requested memory model and address space without a user-level shim.

## Integration Points
The file plugs directly into the NVPTX backend path for atomic operation lowering. Success is judged through assembler-visible patterns such as `(?n)call .* __atomic_exchange_1`, `(?n)call .* __atomic_exchange_2`, `atom.global.exch.b32` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-Wno-long-long" }. Final checks: `{ dg-final { scan-assembler-times "(?n)call .* __atomic_exchange_1" 1 } }`, `{ dg-final { scan-assembler-times "(?n)call .* __atomic_exchange_2" 1 } }`, `{ dg-final { scan-assembler-times "atom.global.exch.b32" 1 } }`, `{ dg-final { scan-assembler-times "atom.global.exch.b64" 1 } }`, `{ dg-final { scan-assembler-times "membar.sys" 4 } }`.
