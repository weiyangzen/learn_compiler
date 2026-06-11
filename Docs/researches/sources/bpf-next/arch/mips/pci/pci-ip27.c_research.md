# Research: sources/bpf-next/arch/mips/pci/pci-ip27.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-ip27.c`
Purpose: SGI IP27/IP29 PCI fixups, mostly NUMA node mapping and IOC3 PHY enablement. Key symbols: `pcibus_to_node()` under `CONFIG_NUMA`, `ip29_fixup_phy()`, and `DECLARE_PCI_FIXUP_FINAL(...)`. Dependencies: SGI SN bridge/controller metadata and IOC3 subsystem IDs. Integration role: late PCI fixup hook adjusts board-specific hardware state after enumeration. Risks/study notes: fixup is intentionally narrow, only activates on NASID 1 and specific IOC3 subsystem IDs.
