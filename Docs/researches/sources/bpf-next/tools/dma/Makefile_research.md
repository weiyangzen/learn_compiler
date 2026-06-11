# Research: sources/bpf-next/tools/dma/Makefile

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/dma/Makefile`
- Purpose: build/install rules for `dma_map_benchmark`.
- Important symbols/config: generated UAPI symlink `include/linux/map_benchmark.h`, `prepare`, and direct compile rule for `dma_map_benchmark.c`.
- Dependencies/integration: standard kernel-tools pattern with `tools/build/Makefile.include`.
- Risks/study notes: direct compile rule bypasses per-object build indirection used in some sibling tools, so customization hooks are limited.
