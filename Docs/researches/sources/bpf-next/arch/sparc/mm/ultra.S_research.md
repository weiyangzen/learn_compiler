# Research: sources/bpf-next/arch/sparc/mm/ultra.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/mm/ultra.S`
Purpose: sparc64 low-level TLB/cache flush implementations for Spitfire, Cheetah, and Hypervisor modes, plus runtime patching and SMP xcall handlers. Important symbols: generic entry points `__flush_tlb_mm/page/pending/kernel_range`, cache helpers like `__flush_icache_page`, optional dcache flushers, patch routines `cheetah_patch_cachetlbops` and `hypervisor_patch_cachetlbops`, and many `xcall_*` trap-level SMP handlers. Dependencies/integration: backend for sparc64 TLB/cache code, hypervisor traps, context register formats, and SMP xcall infrastructure; patchers overwrite generic routines at boot. Risks/study notes: this is highly instruction-count-sensitive assembly with preserved layout assumptions; runtime patching and trap-level retry paths make control flow non-obvious, and Hypervisor/Cheetah differences mainly revolve around context register semantics and demap capabilities.
