# Research: sources/bpf-next/arch/x86/kernel/head64.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/head64.c`
- Purpose: early 64-bit C boot support for dynamic page-table creation, early fault handling, boot-parameter copying, SME/TDX/KASAN sequencing, and transfer into generic kernel init.
- Important symbols: `early_dynamic_pgts`, `next_early_pgt`, `early_pmd_flags`, LA57 globals (`__pgtable_l5_enabled`, `pgdir_shift`, `ptrs_per_p4d`), address-base globals (`page_offset_base`, `vmalloc_base`, `vmemmap_base`).
- Page-table management: `__early_make_pgtable()` allocates early P4D/PUD/PMD pages out of `early_dynamic_pgts`; on exhaustion it calls `reset_early_page_tables()` and retries. `do_early_exception()` uses this to resolve early page faults on demand.
- Boot flow: `x86_64_start_kernel()` clears BSS, resets trampoline mappings, initializes SME/KASAN/TDX/IDT/microcode in a strict order, copies sanitized boot data, then jumps into reservation setup and eventually `start_kernel()`.
- Dependencies/integration: deeply tied to `head_64.S`, early exception handlers, SME/SEV/TDX boot code, and early page-table symbols exported from assembly.
- Risks/study notes: ordering is critical; comments explicitly justify why #PF setup, KASAN, TLB flushes, and boot-data copies happen when they do.
