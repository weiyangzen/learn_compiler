# Research: sources/bpf-next/tools/include/tools/le_byteshift.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/tools/le_byteshift.h`
- Purpose: bytewise helpers for reading/writing unaligned little-endian integers.
- Important symbols: `__get_unaligned_le16/32/64`, `__put_unaligned_le16/32/64`, public `get_unaligned_le*`, `put_unaligned_le*`.
- Dependencies: `<stdint.h>`.
- Integration role: complements `be_byteshift.h` for portable parsing/encoding.
- Risks/study notes: implementation is pure shift/or logic, so it is alignment-safe and ABI-stable for packed on-disk/on-wire formats.
