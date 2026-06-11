# Research: sources/bpf-next/arch/arm64/include/asm/kasan.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kasan.h`
Purpose: arm64 KASAN arch hooks and init declarations. Key symbols: `arch_kasan_set/reset/get_tag`, `kasan_early_init()`, `kasan_init()`. Depends on arm64 memory tagging helpers (`mte-kasan.h`) and KASAN config; integrates with generic KASAN initialization and tag manipulation. Risks/study: on non-generic/non-SW-tags builds, only the generic `kasan_init()` stub remains here, so most behavior moves elsewhere.
