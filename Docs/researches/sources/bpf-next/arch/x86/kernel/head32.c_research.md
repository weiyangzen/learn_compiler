# Research: sources/bpf-next/arch/x86/kernel/head32.c

Source group: `group-000929-69dbe7f76765`
Grouped report: `Docs/researches/groups/group-000929-69dbe7f76765_research.md`

## `sources/bpf-next/arch/x86/kernel/head32.c`
- Purpose: early 32-bit C boot support after assembly entry, including subarch setup and early page-table construction helpers.
- Important functions: `i386_start_kernel()`, `mk_early_pgtbl_32()`, `init_map()`, and optional `zap_early_initrd_mapping()` for `CONFIG_MICROCODE_INITRD32`.
- Boot flow: sets early IDT handlers, loads BSP microcode, sanitizes boot params, applies subarch-specific early setup, initializes CR4 shadow, then enters `start_kernel()`.
- Page-table logic: `mk_early_pgtbl_32()` builds lowmem identity + `PAGE_OFFSET` mappings immediately beyond `__brk_base`, updates `max_pfn_mapped` and `_brk_end`, and optionally maps the early initrd while recording PTE ranges for later teardown.
- Dependencies/integration: paired with `head_32.S`; relies on static page-table arrays (`initial_page_table`/`initial_pg_pmd`) and boot params layout.
- Study note: the code is explicitly careful to work before normal virtual memory helpers are available.
