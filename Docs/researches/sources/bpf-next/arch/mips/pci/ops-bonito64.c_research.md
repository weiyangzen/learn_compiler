# Research: sources/bpf-next/arch/mips/pci/ops-bonito64.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/ops-bonito64.c`
- Purpose: Bonito64 host bridge PCI config-space accessors.
- Key symbols/config: `bonito64_pcibios_config_access()` builds type 0/type 1 config addresses, programs `BONITO_PCIMAP_CFG`, clears/reads abort flags, and accesses memory-mapped config space. `bonito64_pci_ops` wraps this with subword read/modify/write logic.
- Dependencies/integration: depends on Bonito register macros from `<asm/mips-boards/bonito64.h>`.
- Risks/study notes: direct 8/16-bit accesses are impossible, so every subword write reads back a full dword first. Error signaling is via Bonito master/target-abort bits.
