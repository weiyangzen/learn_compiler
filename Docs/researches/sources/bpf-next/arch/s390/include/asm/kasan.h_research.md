# Research: sources/bpf-next/arch/s390/include/asm/kasan.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/kasan.h`
Defines KASAN shadow geometry for s390 when `CONFIG_KASAN` is enabled: scale shift 3, shadow size derived from `_REGION1_SHIFT`, and start/end from `CONFIG_KASAN_SHADOW_OFFSET`. This is architecture address-space layout metadata, not runtime logic. Study together with s390 virtual layout because the formulas assume top-level region sizing.
