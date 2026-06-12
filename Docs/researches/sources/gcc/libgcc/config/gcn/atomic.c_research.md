# Research: sources/gcc/libgcc/config/gcn/atomic.c

## Purpose
This file provides AMD GCN subword atomic operations by lifting byte and halfword compare-exchange semantics onto the hardware-supported 32-bit atomic primitives.

## Important APIs/Data Structures
- Macro families `__SYNC_SUBWORD_COMPARE_AND_SWAP` and `__ATOMIC_COMPARE_EXCHANGE` generate 1-byte and 2-byte forms of legacy `__sync_*` and newer `__atomic_compare_exchange_*` helpers.
- Exported symbols include `__sync_val_compare_and_swap_1/2`, `__sync_bool_compare_and_swap_1/2`, and `__atomic_compare_exchange_1/2`.

## Control Flow
- Each helper aligns the user pointer to the containing 32-bit word, computes masks/shifts, and loops or delegates through the 32-bit atomic primitive until the requested subword compare-exchange contract is satisfied.
- On failure, newer `__atomic_compare_exchange_*` helpers update `*expected` with the observed value.

## Dependencies
- Includes `<stdbool.h>`.
- Depends on existing 32-bit atomics `__sync_val_compare_and_swap_4` and `__atomic_compare_exchange_4`.

## Integration Points
- Supplies missing subword atomics for GCN targets that naturally operate on 32-bit words.
- Can be used by threading/runtime layers needing byte or halfword CAS support.

## Risks
- Subword masking and shift math are the key correctness hazards.
- Atomicity guarantees depend on the underlying 32-bit atomic primitives behaving as expected.

## Test/Build Signals
- Relevant signals are multithreaded byte/halfword CAS tests and conformance of `expected` updates on failure.
