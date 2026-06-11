# Research: sources/bpf-next/arch/powerpc/kernel/eeh.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/eeh.c`
- Purpose: core EEH (Enhanced Error Handling) implementation for PCI error isolation, recovery orchestration, logging, sysfs/proc/debugfs integration, and passthrough coordination.
- Important symbols: global policy/state (`eeh_subsystem_flags`, `eeh_max_freezes`, `eeh_debugfs_no_recover`, `eeh_ops`, `eeh_stats`), fault detection (`eeh_dev_check_failure()`, `eeh_check_failure()`), recovery helpers (`eeh_pci_enable()`, `eeh_unfreeze_pe()`, `eeh_pe_reset_full()`), device lifecycle (`eeh_probe_device()`, `eeh_remove_device()`), and public PE APIs.
- Dependencies: platform EEH ops table, PCI config/MMIO helpers, OF/RTAS/IOMMU infrastructure, PE/edev tree helpers, reboot and bus notifiers, procfs/debugfs, and optional PHB-specific logic for pSeries/powernv.
- Integration role: detects slot isolation when MMIO reads return all-ones, marks PEs isolated, schedules recovery events, saves/restores BAR/config state, mediates reset type, and exposes admin/test controls.
- Risks/study notes: behavior depends heavily on platform callbacks and PE topology; host vs passthrough ownership is tracked via `pass_dev_cnt`; many paths are stateful and concurrency-sensitive, with serialized sections around isolation marking to avoid duplicate recoveries.
