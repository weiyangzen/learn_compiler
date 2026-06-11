# Research: sources/bpf-next/arch/sparc/kernel/tsb.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/tsb.S`
- Purpose: TSB miss handling and TLB reload fast paths for sparc64, plus helper entry points for TSB insert/flush, context switching, copying, and initialization.
- Important symbols/config: `tsb_miss_{dtlb,itlb}`, `tsb_miss_page_table_walk`, `tsb_reload`, `tsb_do_fault`, `__tsb_insert`, `tsb_flush`, `__tsb_context_switch`, `copy_tsb`, `tsb_init`, `NGtsb_init`. Huge-page logic is conditional on `CONFIG_HUGETLB_PAGE || CONFIG_TRANSPARENT_HUGEPAGE`.
- Dependencies/integration: depends on `asm/tsb.h` macros (`TSB_LOAD_QUAD`, `TSB_WRITE`, `USER_PGTABLE_WALK_TL1`, etc.), trap-block per-CPU fields, hypervisor patch sections (`.sun4v_*`), and C handlers such as `do_sparc64_fault()` and `hugetlb_setup()`.
- Risks/study notes: this is TLB-miss path code, so register conventions and patch-site semantics are ABI-critical. The sun4u/sun4v split is partly done by runtime patching, and hugepage allocation from trap context is a subtle integration point.
