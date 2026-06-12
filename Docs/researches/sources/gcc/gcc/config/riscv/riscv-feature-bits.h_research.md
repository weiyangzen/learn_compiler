# Research: sources/gcc/gcc/config/riscv/riscv-feature-bits.h

## Purpose
This header defines the compact data structures used to represent RISC-V feature bits and CPU identity values, mirroring the libgcc-side feature-bit implementation.

## Important APIs/Data Structures
- `#define RISCV_FEATURE_BITS_LENGTH 2`: the bitset currently spans two `unsigned long long` words.
- `struct riscv_feature_bits`:
  - `unsigned length`
  - `unsigned long long features[RISCV_FEATURE_BITS_LENGTH]`
- `struct riscv_cpu_model`:
  - `unsigned mvendorid`
  - `unsigned long long marchid`
  - `unsigned long long mimpid`

## Control Flow
There is no control flow. This file is a layout contract for code that fills or consumes feature-bit arrays and CPU identification triples.

## Dependencies
The header states that it corresponds to `libgcc/config/riscv/feature_bits.c`, so it is part of a cross-component ABI contract. Within the listed subset, it also aligns conceptually with `riscv-ext.def`, which assigns feature-bit group and bit-position metadata.

## Integration Points
- Provides a stable type for representing `__riscv_feature_bits`-style capability information.
- Provides a compact CPU model identity structure likely used when matching runtime CPU IDs to feature sets.

## Risks
Because this is effectively a data-layout header, the biggest risk is ABI drift. Changing `RISCV_FEATURE_BITS_LENGTH` or field widths would break any producer/consumer pair that assumes the current layout. The fixed array length also means the extension registry must stay within the current bit budget or coordinate an ABI expansion.

## Test/Build Signals
There are no direct tests here. Failures would show up as compile-time structure mismatches or, more subtly, as runtime misinterpretation of feature-bit payloads if the header and its counterpart implementation diverge.
