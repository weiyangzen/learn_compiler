# Research: sources/binutils-gdb/gas/bignum.h

Source group: `group-000171-5f0beacdfb41`
Grouped report: `Docs/researches/groups/group-000171-5f0beacdfb41_research.md`

## `sources/binutils-gdb/gas/bignum.h`
- Defines the base “littlenum” representation used by GAS arbitrary-precision integer and floating helpers.
- Important configuration: 16-bit `LITTLENUM_TYPE`, `LITTLENUM_NUMBER_OF_BITS`, `LITTLENUM_RADIX`, `LITTLENUM_MASK`, and `CHARS_PER_LITTLENUM`.
- Dependencies are minimal; consumers rely on these constants for storage layout and arithmetic.
- Integration role: ABI-relevant internal numeric format shared across flonum/bignum code paths.
- Risks/study notes: changing these constants would have wide algorithmic impact; many routines assume this exact radix/bit-width relationship.
