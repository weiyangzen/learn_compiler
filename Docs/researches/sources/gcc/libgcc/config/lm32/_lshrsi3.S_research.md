# Research: sources/gcc/libgcc/config/lm32/_lshrsi3.S

## Purpose
This file implements LM32's software helper for 32-bit logical right shift, zero-filling the high bits as the value is shifted down.

## Important APIs/Data Structures
- The exported symbol is `__lshrsi3`.
- Labels `__lshrsi3_31` through `__lshrsi3_0` form the unrolled control-flow ladder.
- Instruction `srui` performs the one-bit logical shift step.

## Control Flow
- The routine masks the count to five bits, computes an address into the unrolled ladder, and branches there.
- Each fall-through step executes `srui r1, r1, 1` once, so the number of executed steps matches the requested shift count.
- As in the other LM32 shift helpers, the PIC path uses GOT materialization while the non-PIC path builds the label address directly.

## Dependencies
- The file depends on LM32 ABI register placement and assembler relocation support.
- It mirrors the same structural pattern as `_ashlsi3.S` and `_ashrsi3.S`, keeping the target runtime consistent.

## Integration Points
- GCC calls `__lshrsi3` for unsigned right shifts that are lowered out of line on LM32.
- Together with the arithmetic shift helpers, it completes the target's basic software bit-manipulation runtime support.

## Risks
- Large counts are silently reduced modulo 32 to match hardware behavior, which is a deliberate but target-specific semantic choice.
- Any accidental use of arithmetic shift instructions here would create hard-to-find unsigned arithmetic bugs.

## Test/Build Signals
- The main validation signal is that LM32 binaries using unsigned right shifts link and compute correct results.
- Because the helper is tiny and branchless after entry, runtime failures are usually straightforward to localize.
