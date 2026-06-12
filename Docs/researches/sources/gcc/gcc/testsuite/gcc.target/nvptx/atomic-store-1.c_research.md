# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/atomic-store-1.c

## Purpose
Test the atomic store expansion for sm <= sm_6x targets, shared state space. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Important types or tagged objects: `memmodel`. Builtin or runtime touchpoints: `__atomic_store_n`. Attributes explicitly exercised include `shared`. Representative backend artifacts include `atom.shared.exch.b32[ ]+_,`, `atom.shared.exch.b64[ ]+_,`, `membar.cta`.

## Control Flow
`main` emits atomic builtins whose exact opcode or address-space selection is part of the test contract.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-misa=sm_53 -mptx=_" }`. Atomic tests rely on the backend recognizing the requested memory model and address space without a user-level shim.

## Integration Points
The file plugs directly into the NVPTX backend path for option-to-macro mapping and PTX target selection. Success is judged through assembler-visible patterns such as `atom.shared.exch.b32[ ]+_,`, `atom.shared.exch.b64[ ]+_,`, `membar.cta` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-misa=sm_53 -mptx=_" }. Final checks: `{ dg-final { scan-assembler-times "atom.shared.exch.b32\[\t \]+_," 1 } }`, `{ dg-final { scan-assembler-times "atom.shared.exch.b64\[\t \]+_," 1 } }`, `{ dg-final { scan-assembler-times "membar.cta" 4 } }`.
