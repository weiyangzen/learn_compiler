# Research: sources/bpf-next/arch/parisc/include/uapi/asm/bitsperlong.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/bitsperlong.h`
Purpose: publishes word size to userspace headers.

Important symbols/configuration:
- `__BITS_PER_LONG` is 64 under `__LP64__`, else 32.
- Includes generic follow-on header.

Dependencies/integration:
- Consumed by many UAPI structs for layout branching.

Risks/study notes:
- Affects structure packing across multiple other UAPI headers in this set.
