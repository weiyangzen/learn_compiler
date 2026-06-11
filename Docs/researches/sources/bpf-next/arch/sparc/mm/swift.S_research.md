# Research: sources/bpf-next/arch/sparc/mm/swift.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/mm/swift.S`
Purpose: assembly cache/TLB primitives for Fujitsu Swift/MicroSparc-II. Important symbols: `swift_flush_cache_*`, `swift_flush_page_*`, `swift_flush_sig_insns`, `swift_flush_tlb_*`; current build uses the simple tag-clearing path under `#if 1`, while older more precise routines remain compiled out for reference. Dependencies/integration: selected by `init_swift()` in `srmmu.c` via `swift_ops`; depends on MM/VMA offsets and SRMMU ASIs. Risks/study notes: file documents broken/abandoned precise flush logic, so behavior is intentionally coarse; context switching and PSR interrupt masking in compiled-out paths show where precision would have been delicate.
