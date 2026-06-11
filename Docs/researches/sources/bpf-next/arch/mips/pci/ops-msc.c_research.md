# Research: sources/bpf-next/arch/mips/pci/ops-msc.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/ops-msc.c`
- Purpose: MSC01 host bridge PCI config accessors.
- Key symbols/config: `msc_pcibios_config_access()` programs `MSC01_PCI_CFGADDR/CFGDATA`, clears interrupt status bits before access, and checks master/target abort bits afterward. `msc_pci_ops` wraps byte/word/dword access.
- Dependencies/integration: uses `<asm/mips-boards/msc01_pci.h>` register macros.
- Risks/study notes: conventional pattern, but abort signaling is through the controller interrupt-status register rather than config readback.
