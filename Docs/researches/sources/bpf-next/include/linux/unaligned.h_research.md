# Research: sources/bpf-next/include/linux/unaligned.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/unaligned.h`
Purpose: architecture-generic unaligned load/store helpers with explicit endianness handling. Important symbols are `get_unaligned`/`put_unaligned`, endian-specific helpers for 16/24/32/48/64-bit values, and the dependency on packed-struct primitives plus byteorder conversions. Integration role is pervasive in parsing on-wire and on-disk binary formats without undefined behavior on strict-alignment CPUs. Study note/risk: helpers return CPU-endian values, so callers must pick `le*`/`be*` variants carefully instead of mixing raw packed accesses with manual shifts.
