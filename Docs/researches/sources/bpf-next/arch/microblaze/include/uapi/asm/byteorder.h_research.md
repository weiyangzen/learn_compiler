# Research: sources/bpf-next/arch/microblaze/include/uapi/asm/byteorder.h

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/include/uapi/asm/byteorder.h`
Userspace-visible endian selector: chooses `little_endian.h` vs `big_endian.h` via `__MICROBLAZEEL__`. This is ABI-critical for struct layout and libgcc helpers; a wrong compile-time endian macro would corrupt data interpretation everywhere.
