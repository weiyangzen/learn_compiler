# Research: sources/bpf-next/arch/x86/kernel/mmconf-fam10h_64.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/mmconf-fam10h_64.c`
- Purpose: detects and optionally enables AMD Family 10h MMCONFIG space when firmware/platform setup is insufficient.
- Key symbols/config: `fam10h_pci_mmconf_base`, probe table `pci_probes[]`, `get_fam10h_pci_mmconf_base()`, `fam10h_check_enable_mmcfg()`, DMI callback `set_check_enable_amd_mmconf()`, and `check_enable_amd_mmconf_dmi()`.
- Dependencies/integration: uses early PCI config reads, AMD MSRs for SYS_CFG/TOP_MEM2/MMIO_CONF_BASE, ACPI enable state, DMI system matching, and global `pci_probe` flags.
- Risks/study notes: placement logic avoids reserved HT address space and existing high-MMIO windows; code only trusts already-enabled MMCONFIG for certain bus-range cases; DMI hook merely turns on the later enablement path.
