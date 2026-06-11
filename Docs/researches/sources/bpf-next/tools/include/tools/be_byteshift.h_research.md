# Research: sources/bpf-next/tools/include/tools/be_byteshift.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/tools/be_byteshift.h`
- Purpose: endian-safe helpers for reading/writing unaligned big-endian integers from byte buffers.
- Important symbols: `__get_unaligned_be16/32/64`, `__put_unaligned_be16/32/64`, public `get_unaligned_be*`, `put_unaligned_be*`.
- Dependencies: `<stdint.h>`.
- Integration role: low-level serialization/deserialization utility for tooling that cannot assume alignment.
- Risks/study notes: these helpers are bytewise and portable, but only cover 16/32/64-bit scalar cases.
