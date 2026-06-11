# Research: sources/bpf-next/arch/arm/include/uapi/asm/hwcap.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/hwcap.h`
Purpose: UAPI exposure of ARM `AT_HWCAP`/`AT_HWCAP2` feature bits. Important symbols/config: many `HWCAP_*` and `HWCAP2_*` flags, plus composed `HWCAP_IDIV`. Dependencies/integration: used by loader/libc/runtime feature dispatch and by kernel ELF code. Risks/study: feature bit meaning is stable ABI even if internal detection evolves.
