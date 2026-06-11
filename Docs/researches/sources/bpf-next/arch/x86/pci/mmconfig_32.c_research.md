# Research: sources/bpf-next/arch/x86/pci/mmconfig_32.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/mmconfig_32.c`
- Purpose: 32-bit x86 MMCONFIG backend using a single fixmap window retargeted per device access.
- Important symbols: `pci_exp_set_dev_base()`, cached `mmcfg_last_accessed_device`/`_cpu`, `pci_mmcfg_read()` / `_write()`, and exported `pci_mmcfg` raw ops.
- Dependencies/config: uses `FIX_PCIE_MCFG`, `pci_config_lock`, `pci_mmconfig_lookup()`, and MMIO config helpers.
- Integration role: provides `raw_pci_ext_ops` for 32-bit ECAM access once shared MMCONFIG discovery has succeeded.
- Risks/study notes: correctness depends on `pci_config_lock` because the fixmap slot is global and retargeted per access. This backend optimizes repeated accesses on the same CPU/device but is inherently serialized.
