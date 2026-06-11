# Research: sources/bpf-next/mm/init-mm.c

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/init-mm.c`
Defines the global `init_mm`, the kernel’s canonical `mm_struct`, and fills immutable-ish bootstrap fields. `setup_initial_init_mm()` sets code/data/brk ranges after early boot setup.

Important symbols are `init_mm`, `vma_dummy_vm_ops`, and architecture hook `INIT_MM_CONTEXT`. Dependencies are mm core types, maple tree init, locks, `swapper_pg_dir`, namespaces, and optional config fields like per-VMA lock and MM CID state.

Integration role is foundational: many kernel-only mappings and page-table operations in this subset use `init_mm` directly, including HVO and KASAN shadow setup. Risk is low here; this file is mostly static initialization, but layout/config fields must match broader mm expectations.
