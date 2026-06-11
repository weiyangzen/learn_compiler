# Research: sources/bpf-next/arch/x86/mm/debug_pagetables.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/mm/debug_pagetables.c`
Purpose: debugfs module exposing page-table dumps for kernel/current mm/EFI mappings. Important symbols: `ptdump_show`, `ptdump_curknl_show`, optional `ptdump_curusr_show`/`ptdump_efi_show`, `debugfs_create_file()`, and module init/exit. Dependencies/integration: thin wrapper over `ptdump_walk_pgd_level_debugfs()` from `dump_pagetables.c`. Risks: debugfs-only diagnostic surface, but it exposes sensitive mapping layout to privileged readers; functionality is compile-time gated on PTI/EFI/x86-64 options.
