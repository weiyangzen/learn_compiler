# Research: sources/bpf-next/arch/powerpc/mm/pgtable_64.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/pgtable_64.c`
64-bit pgtable support with Book3S_64-specific exported layout globals. It defines page-table page extraction helpers (`p4d_page()`, `pud_page()`, `pmd_page()`) that understand huge-vmap leaf entries, and under `CONFIG_STRICT_KERNEL_RWX` it delegates rodata/NX enforcement to radix- or hash-specific implementations.

Dependencies are mainly type/layout macros and Book3S_64 MMU feature flags. Integration role is modest in this subset: it is the 64-bit glue exposing global table geometry and strict-RWX entry points. Study note: many globals here are ABI-like shared state for other MM subsystems, even though this file itself does little logic.
