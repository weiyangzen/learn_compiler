# Research: sources/bpftrace/src/stdlib/include/linux/byteorder/big_endian.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/byteorder/big_endian.h`
- Purpose: byte-order conversion layer specialized for big-endian targets.
- Important symbols: constant and runtime conversion macros such as `__constant_cpu_to_le32`, `__cpu_to_be16`, pointer helpers like `__cpu_to_le64p()`, and in-place helpers like `__cpu_to_le32s()`.
- Dependencies: `linux/stddef.h`, `linux/types.h`, `linux/swab.h`; relies on `__force`, `__be*`, `__le*`, and swab primitives from included headers.
- Integration role: provides the low-level endianness ABI used by networking, perf, and other UAPI structs with explicit byte-order annotations.
- Risks/study notes: on big-endian, BE conversions are mostly no-ops while LE conversions swap; pointer helpers cast away qualifier types aggressively, so correctness depends on matching annotated types.
