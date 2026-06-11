# Research: sources/bpf-next/arch/x86/xen/grant-table.c

Source group: `group-000955-3f019cfa9839`
Grouped report: `Docs/researches/groups/group-000955-3f019cfa9839_research.md`

## `sources/bpf-next/arch/x86/xen/grant-table.c`
- Purpose: x86-specific virtual mapping support for Xen grant-table shared and status frames.
- Important symbols: `arch_gnttab_map_shared()`, `arch_gnttab_map_status()`, `arch_gnttab_unmap()`, `arch_gnttab_init()`, helper `arch_gnttab_valloc()`, and PVH initcall `xen_pvh_gnttab_setup()`.
- Behavior: preallocates VM space and records PTE pointers, then maps grant MFNs into that space by installing `mfn_pte()` entries in `init_mm`.
- Dependencies/integration: uses Xen grant-table APIs and, on PVH, ballooned-page translation setup via `xen_xlate_map_ballooned_pages()`.
- Risks: direct PTE manipulation assumes the reserved VM area/PTE arrays stay consistent; unmap simply zeros PTEs and does not add extra validation. The PVH setup must run before core grant-table init.
- Study notes: shared/status mappings are separated structurally but implemented identically.
