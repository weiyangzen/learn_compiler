# Research: sources/bpf-next/arch/arm/include/asm/kasan_def.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/kasan_def.h`
Purpose: defines ARM KASAN shadow address-space layout. Important symbols are `KASAN_SHADOW_OFFSET`, `KASAN_SHADOW_END`, and `KASAN_SHADOW_START`, with extensive comments describing how lowmem is repurposed for shadow mapping. Depends on `CONFIG_KASAN_SHADOW_OFFSET` and a fixed 1:8 shadow scale. Risks/study: this is architecture address-space ABI for KASAN; changing offsets would affect boot/page-table assumptions.
