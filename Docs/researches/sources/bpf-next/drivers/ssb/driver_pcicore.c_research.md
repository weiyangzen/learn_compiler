# Research: sources/bpf-next/drivers/ssb/driver_pcicore.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/driver_pcicore.c`
- Purpose: Broadcom PCI/PCIe core driver, handling both client mode and optional host-mode operation for external PCI behind an SSB PCI core.
- Important symbols: `ssb_pcicore_init`, host-mode config-space accessors, `ssb_pcicore_plat_dev_init`, `ssb_pcicore_pcibios_map_irq`, PCIe MDIO helpers, and `ssb_pcicore_dev_irqvecs_enable`.
- Configuration role: host-mode code is compiled only with `CONFIG_SSB_PCICORE_HOSTMODE`; general PCI-core support is under `CONFIG_SSB_DRIVER_PCICORE`.
- Dependencies/integration: uses SSB core register access, Linux PCI controller registration, GPIO helpers for CardBus reset, and MIPS IRQ routing. `embedded.c` calls its platform IRQ mapping/fixup helpers.
- Risks: host-mode implementation is explicitly MIPS-specific (`get_dbe`, `set_io_port_base`, physical `ioremap` of config windows). Numerous revision-specific PCIe/SerDes workarounds are hardcoded and only partially documented in comments.
- Study notes: separate the file into three domains: host-mode bridge logic, workaround logic, and generic/client-mode init. `ssb_pcicore_dev_irqvecs_enable()` is the runtime hook that enables interrupt routing for downstream SSB devices on PCI hosts.
