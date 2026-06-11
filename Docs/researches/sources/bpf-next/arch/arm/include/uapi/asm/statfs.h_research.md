# Research: sources/bpf-next/arch/arm/include/uapi/asm/statfs.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/statfs.h`
Purpose: ARM `statfs64` packing policy. Important symbols/config: `ARCH_PACK_STATFS64` packed/aligned attribute, then generic statfs inclusion. Dependencies/integration: smooths EABI padding differences for dual-ABI support. Risks/study: small header, but packing choice is ABI-sensitive.
