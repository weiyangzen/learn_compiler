# Research: sources/bpf-next/arch/s390/mm/dump_pagetables.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/dump_pagetables.c`
- Purpose: s390 kernel page-table introspection and W+X validation. It drives the generic `ptdump` walker, formats contiguous protection ranges, and optionally exposes `/sys/kernel/debug/kernel_page_tables`.
- Important symbols: `struct pg_state` carries walk/output state; `note_page*()` collapse entries into ranges; `ptdump_check_wx()` scans `init_mm` for writable+executable mappings; `pt_dump_init()` computes `max_addr`, builds sorted address markers, and registers debugfs.
- Dependencies/config: relies on generic `linux/ptdump.h`, s390 page-bit definitions, `nospec_uses_trampoline()`, `cpu_has_bear()`, `cpu_has_nx()`, and `cpa_mutex`. Extra markers depend on `CONFIG_KFENCE`, `CONFIG_KMSAN`, `CONFIG_KASAN`; user-facing dump depends on `CONFIG_PTDUMP_DEBUGFS`.
- Integration role: debugging/safety glue between architecture page-table formats and generic dump walking; also part of boot-time security posture via W+X checks.
- Risks: `markers` are global heap state built once at init; bad marker ordering would corrupt section boundaries in output. W+X accounting intentionally exempts lowcore page 0/1 cases, so reviewers should preserve that hardware-specific exception logic.
- Study notes: `ptdump_cmp()` is subtle: identical start addresses are ordered by containment so nested areas print correctly. `max_addr` is derived from `kernel_asce` table type, not a fixed constant.
