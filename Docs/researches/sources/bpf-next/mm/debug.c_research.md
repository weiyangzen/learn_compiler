# Research: sources/bpf-next/mm/debug.c

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/debug.c`
- Purpose: MM debugging support for dumping page/folio/VMA/MM state and exposing flag-name tables for tracing/debug output.
- Important symbols/config: `migrate_reason_names`, `pageflag_names`, `gfpflag_names`, `vmaflag_names`, `dump_page()`, `dump_vma()`, `dump_mm()`, `dump_vmg()`, and boot option parser `setup_vm_debug`.
- Dependencies: MM internals, trace event flag tables, migration/page-owner support, and optional config blocks such as `CONFIG_DEBUG_VM`, `CONFIG_MEMCG`, `CONFIG_MMU_NOTIFIER`.
- Integration role: shared diagnostic library used by other MM code paths when corruption/assertion/debug scenarios need rich state dumps.
- Risks: dump paths intentionally trade accuracy for observability in some races, e.g. reading pageblock/CMA-related state without zone lock.
- Study notes: `__dump_folio()` is the most information-dense function; it shows what the kernel considers the essential debug surface for folio/page state.
