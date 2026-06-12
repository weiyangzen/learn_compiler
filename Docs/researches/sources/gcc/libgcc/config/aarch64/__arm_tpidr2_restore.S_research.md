# Research: sources/gcc/libgcc/config/aarch64/__arm_tpidr2_restore.S

## Purpose
This routine restores lazily-saved SME ZA state from a caller-provided TPIDR2 block back into architectural ZA storage.

## Important APIs/Data Structures
The API is `__arm_tpidr2_restore`, using variant PCS and taking `x0` as a pointer to a TPIDR2-format block. The implicit data structure is the block layout: pointer at offset 0, number of ZA save slices at offset 8, and reserved bytes at offsets 10 and 12.

## Control Flow
It first rejects the call if `TPIDR2_EL0` is already nonzero, then validates the reserved bytes in the supplied block. If the save buffer pointer or slice count is zero, it returns early. Otherwise it loops over ZA slices sixteen at a time using `ldr za[...]` instructions and `addsvl`, stopping when all recorded slices are restored. Validation failure branches to a framed abort path that records `cntd`, stops streaming mode, and calls `abort`.

## Dependencies
It depends on `aarch64-asm.h`, the AArch64 SME instruction set, and libc `abort`.

## Integration Points
This is the inverse of `__arm_tpidr2_save` and supports lazy ZA management used by unwinding and signal-frame recovery logic.

## Risks
The block layout is ABI-sensitive and only lightly validated. Any caller that passes malformed metadata can trigger an abort path rather than a recoverable error.

## Test/Build Signals
Build success requires assembler support for the raw SME encodings and unwind directives. Runtime signals are successful no-op behavior on empty blocks, correct restore of stored slices, and hard abort on inconsistent reserved fields or active `TPIDR2_EL0`.
