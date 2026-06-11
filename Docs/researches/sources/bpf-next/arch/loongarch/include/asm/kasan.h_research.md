# Research: sources/bpf-next/arch/loongarch/include/asm/kasan.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kasan.h`
Describes LoongArch KASAN shadow mapping layout. It partitions cached/uncached/writecombine direct-map segments plus vmalloc into shadow regions, computes `KASAN_SHADOW_*` offsets/sizes, declares conversion helpers, and exposes early shadow page/init entry points. Integration is MM sanitization; the main study point is segment-aware shadow translation rather than a single linear mapping rule.
