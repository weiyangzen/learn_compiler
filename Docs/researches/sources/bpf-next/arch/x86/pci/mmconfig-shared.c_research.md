# Research: sources/bpf-next/arch/x86/pci/mmconfig-shared.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/mmconfig-shared.c`
- Purpose: common ECAM/MMCONFIG region management for x86: discover ECAM windows from known host bridges or ACPI MCFG, validate reservation, maintain the region list, and insert/remove resources.
- Important symbols: `struct pci_mmcfg_region` list operations, hostbridge probes (`pci_mmcfg_e7520`, `pci_mmcfg_intel_945`, `pci_mmcfg_amd_fam10h`, `pci_mmcfg_nvidia_mcp55`), `pci_parse_mcfg()`, `pci_mmcfg_reserved()`, `pci_mmconfig_insert()` / `_delete()`, and early/late init paths.
- Dependencies/config: ACPI, EFI, E820, mutex/RCU, architecture-specific map/unmap hooks, APEI filter hook, and `pci_probe` flag bits.
- Integration role: canonical source of ECAM topology for both 32-bit and 64-bit backends; it decides whether MMCONFIG is trustworthy and exposes hotplug-time insertion/deletion for host bridges.
- Risks/study notes: reservation validation is nuanced and changes between early and late boot; pre-2016 firmware gets stricter E820 checks, later systems rely more on ACPI/EFI evidence. This file is where “MCFG exists” becomes “Linux will actually use ECAM.”
