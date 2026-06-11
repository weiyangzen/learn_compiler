# Research: sources/bpf-next/arch/powerpc/sysdev/mpic_msi.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/mpic_msi.c`
- Purpose: MPIC MSI allocator setup and reservation helpers.
- Key symbols/config: `mpic_msi_reserve_hwirq()`, `mpic_msi_init_allocator()`, and U3-specific fallback `mpic_msi_reserve_u3_hwirqs()` that reserves hardware lines by scanning DT interrupts.
- Dependencies/integration/risks: built on `msi_bitmap`; if DT does not provide `msi-available-ranges`, allocator success depends on the platform-specific fallback path being applicable.
