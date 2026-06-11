# Research: sources/bpf-next/arch/mips/pci/ops-gt64xxx_pci0.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/ops-gt64xxx_pci0.c`
- Purpose: Galileo GT64xxx PCI0 host bridge config accessors.
- Key symbols/config: `gt64xxx_pci0_pcibios_config_access()` writes `GT_PCI0_CFGADDR_OFS`, uses special read/write paths for device 0 on bus 0, and checks `GT_INTRCAUSE_*ABORT0` bits. `gt64xxx_pci0_ops` adds byte/word packing.
- Dependencies/integration: built around `<asm/gt64120.h>` register definitions.
- Risks/study notes: slot 31 on bus 0 is explicitly blocked because of a Galileo bug; device-0 special handling suggests host bridge self-access differs from normal devices.
