# Research: sources/bpf-next/arch/powerpc/platforms/pseries/iommu.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/iommu.c`
- Purpose: pSeries PCI DMA/IOMMU implementation for bare-metal and LPAR, including TCE table management, dynamic DMA windows (DDW), and optional IOMMU API/VFIO table-group support.
- Important symbols/config: `iommu_pseries_alloc_table/group()`, `iommu_table_pseries_ops`, `iommu_table_lpar_multi_ops`, `enable_ddw()`, `spapr_tce_table_group_ops`, `iommu_init_early_pSeries()`. Behavior is heavily gated by `CONFIG_IOMMU_API`, `CONFIG_SPAPR_TCE_IOMMU`, firmware feature bits (`FW_FEATURE_LPAR`, `PUT_TCE_IND`, `STUFF_TCE`), and boot params `disable_ddw` / `multitce=off`.
- Dependencies: RTAS (`ibm,query/create/remove/reset-pe-dma-window`), paravirt hcalls (`plpar_tce_*`), OF properties (`ibm,dma-window`, `ibm,ddw-applicable`, `ibm,ddw-extensions`, `DIRECT64_PROPNAME`, `DMA64_PROPNAME`), PCI `pci_dn`/PHB state, Linux IOMMU core, memory/OF notifier chains.
- Integration role: installs `pseries_pci_controller_ops.{dma_bus_setup,dma_dev_setup,iommu_bypass_supported}`, sets `dma_iommu_ops`, creates per-device/per-bus table groups, optionally enables DDW direct mapping and dynamic windows, and updates mappings on memory hotplug / OF detach.
- Risks: large state machine around default-window removal vs DDW creation, multiple shared lists (`dma_win_list`, `failed_ddw_pdn_list`) with mixed lock types, fallback/error paths that must keep OF properties and table slots (`tables[0]`/`tables[1]`) consistent, and direct-map assumptions bounded by `ddw_memory_hotplug_max()` / vPMEM handling.
- Study notes: table index `0` is the default window, index `1` is an extra DDW unless the default is removed; direct DDW pre-populates TCEs for RAM via `walk_system_ram_range()`, while dynamic DDW builds a new `iommu_table`; notifier cleanup mirrors the OF/runtime DDW bookkeeping.
