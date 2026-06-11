# Research: sources/bpf-next/include/trace/events/mmflags.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/mmflags.h`
- Purpose: shared flag-decoding support for MM tracepoints, exporting GFP/page/VMA/compaction/zone/LRU enums and pretty-printers.
- Important symbols: `show_gfp_flags`, `show_page_flags`, `show_vma_flags`, plus enum export macros for compaction status/priority, zone types, and LRU names.
- Dependencies/integration: heavily Kconfig-sensitive (`CONFIG_KASAN_HW_TAGS`, `CONFIG_MMU`, `CONFIG_COMPACTION`, zone configs, etc.), so available flags vary by build.
- Risk/study note: this file is infrastructure, not tracepoints; downstream trace schema readability depends on these mappings matching the compiled kernel configuration.
