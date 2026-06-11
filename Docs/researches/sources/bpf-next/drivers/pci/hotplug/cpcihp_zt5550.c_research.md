# Research: sources/bpf-next/drivers/pci/hotplug/cpcihp_zt5550.c

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpcihp_zt5550.c`
- Purpose: Ziatech ZT5550-specific CompactPCI host controller driver with MMIO control registers and optional IRQ-driven ENUM handling.
- Important symbols/config: module params `debug`, `poll`; controller init `zt5550_hc_config()`; IRQ ops `zt5550_hc_enable_irq`, `zt5550_hc_disable_irq`, `zt5550_hc_check_irq`; PCI driver `zt5550_hc_driver`.
- Integration role: discovers the ZT5550 host controller by PCI ID, maps its MMIO region, wires controller ops into the CompactPCI core, finds the DEC 21154 bridge used for the cPCI bus, and manages slots `0x0a` through `0x0f`.
- Dependencies: register definitions from `cpcihp_zt5550.h`, PCI core, IRQ subsystem, and `cpci_hotplug` core.
- Risks: bus topology is board-specific and hardcoded to the DEC 21154 subordinate bus and fixed slot range; `zt5550_hc_cleanup()` never nulls globals, so repeated probing assumptions are fragile.
- Study notes: this file is mostly board discovery and interrupt plumbing; the actual hotplug policy still lives in the shared CompactPCI core.
