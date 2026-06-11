# Research: sources/bpf-next/arch/x86/pci/mmconfig_64.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/mmconfig_64.c`
- Purpose: 64-bit ECAM backend that permanently maps full ECAM regions so config space can be accessed locklessly through per-region virtual bases.
- Important symbols: `pci_dev_base()`, `mcfg_ioremap()`, `pci_mmcfg_read()` / `_write()`, `pci_mmcfg_arch_map()` / `_unmap()`, and `pci_mmcfg_arch_init()`.
- Dependencies/config: relies on shared `pci_mmcfg_list`, `ioremap`, RCU lookup, and MMIO config helpers.
- Integration role: architecture-specific half of MMCONFIG on x86_64; after mapping every discovered region it installs `raw_pci_ext_ops = &pci_mmcfg`.
- Risks/study notes: failure to map any region aborts the whole 64-bit MMCONFIG setup. Compared with 32-bit, the design trades memory for simplicity and concurrency.
