# Research: sources/bpftrace/src/stdlib/include/linux/byteorder/little_endian.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/byteorder/little_endian.h`
- Purpose: byte-order conversion layer specialized for little-endian targets.
- Important symbols: same API surface as `big_endian.h`, but with opposite swap/no-op behavior; e.g. `__cpu_to_le32()` is identity while `__cpu_to_be32()` swaps.
- Dependencies: `linux/stddef.h`, `linux/types.h`, `linux/swab.h`.
- Integration role: architecture-selected backend for UAPI/kernel code that manipulates explicit-endian fields.
- Risks/study notes: symmetry with the big-endian header matters for ABI; multi-buffer/network code must still use annotated conversions rather than assuming host order.
