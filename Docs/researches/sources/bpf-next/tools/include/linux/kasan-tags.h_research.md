# Research: sources/bpf-next/tools/include/linux/kasan-tags.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/kasan-tags.h`
Purpose: constants for KASAN memory-tag values. Important symbols: `KASAN_TAG_KERNEL`, `KASAN_TAG_INVALID`, `KASAN_TAG_MAX`, and `KASAN_TAG_MIN`, with the minimum changing under `CONFIG_KASAN_HW_TAGS`. Integration role: shared tag constants for tooling or headers that need tag-range awareness. Risk/study note: tag semantics are configuration-dependent.
