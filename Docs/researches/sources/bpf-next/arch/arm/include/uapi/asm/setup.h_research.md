# Research: sources/bpf-next/arch/arm/include/uapi/asm/setup.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/setup.h`
Purpose: ARM boot parameter ATAG ABI definitions. Important symbols/config: `ATAG_*` constants, tag payload structs, generic `struct tag`, iterator helpers (`tag_next`, `tag_size`, `for_each_tag`). Dependencies/integration: consumed by bootloaders, `atags_*` kernel code, and proc export. Risks/study: old but still ABI-significant; helpers rely on word-sized tag lengths.
