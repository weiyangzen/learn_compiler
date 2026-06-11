# Research: sources/bpf-next/drivers/ufs/host/tc-dwc-g210-pci.c

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/tc-dwc-g210-pci.c`
- Purpose: PCI glue for the Synopsys G210 UFS test chip built on the DWC UFS controller.
- Important symbols: module parameter `tc_type` selects 20-bit vs 40-bit PHY setup by mutating `tc_dwc_g210_pci_hba_vops.phy_initialization`; probe uses `pcim_enable_device()`, `pcim_iomap_region()`, `ufshcd_alloc_host()`, and `ufshcd_init()`.
- Dependencies: requires shared helpers from `ufshcd-dwc.h` and `tc-dwc-g210.h`, Synopsys PCI IDs `0xB101/0xB102`, and ufshcd system/runtime PM ops.
- Integration role: thin transport binding that selects the correct PHY configuration routine and hands the rest to generic ufshcd PCI init.
- Risks: `tc_type` is mandatory and invalid values return `-EPERM`; variant ops are mutable global state, so the module parameter affects all devices uniformly; no extra validation of MMIO layout beyond BAR0 mapping.
- Study notes: useful example of the older ufshcd PCI path where the glue directly assigns `hba->vops`.
