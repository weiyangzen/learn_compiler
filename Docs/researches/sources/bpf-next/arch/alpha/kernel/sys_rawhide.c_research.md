# Research: sources/bpf-next/arch/alpha/kernel/sys_rawhide.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_rawhide.c`
- Rawhide support for multi-hose MCPCIA systems, with per-hose IRQ masks and SRM-specific vector normalization.
- Important symbols: `hose_irq_masks[]`, `cached_irq_masks[]`, `rawhide_irq_type`, `rawhide_srm_device_interrupt`, `rawhide_init_irq`, `rawhide_map_irq`, vector `rawhide_mv`.
- Dependencies/integration: relies on `mcpcia_init_hoses`, hose list from PCI setup, MCPCIA mask/request registers, i8259/ISA DMA init, and `COMMON_TABLE_LOOKUP` with hose-index offsetting.
- Risks/study notes: comments admit only the boot CPU handles interrupts; non-existent hoses are detected by zeroed cached masks; SRM vectors require hose-dependent renumbering and a special SCSI case; `kill_arch` is `NULL` here.
