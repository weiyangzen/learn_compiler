# Research: sources/bpf-next/arch/mips/pci/pci-bcm1480.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/pci-bcm1480.c`
- Purpose: BCM1480 native PCI host glue: config-space access, controller resources, and early bus registration.
- Key symbols/config: config space is a 16MB `ioremap()`ed window accessed with `READCFG32/WRITECFG32`. `bcm1480_bus_status` tracks host vs device mode. `bcm1480_controller` defines IO/MEM resources and `io_offset`.
- Dependencies/integration: init path reads firmware/system config to determine host mode, sets `pci_set_flags(PCI_PROBE_ONLY)`, maps IO space, and registers a static `pci_controller`.
- Risks/study notes: device-mode handling effectively hides bus-0 devices. This code assumes firmware assigned resources and only optionally enables expanded memory via a bridge register write.
