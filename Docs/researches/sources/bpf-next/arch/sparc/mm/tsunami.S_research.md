# Research: sources/bpf-next/arch/sparc/mm/tsunami.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/mm/tsunami.S`
Purpose: cache/TLB primitives and block-copy setup for TI Tsunami/MicroSparc-I. Important symbols: `tsunami_flush_cache_*`, `tsunami_flush_tlb_*`, `tsunami_flush_sig_insns`, `tsunami_copy_1page`, `tsunami_setup_blockops`. Dependencies/integration: `srmmu.c` installs `tsunami_ops` and calls `tsunami_setup_blockops()` to patch `__copy_1page`; code relies on VMA/MM offsets and SRMMU ASIs. Risks/study notes: most cache/TLB operations are coarse global/context flushes; `tsunami_setup_blockops()` self-copies instructions into the generic block op hook, so code size/layout matters.
