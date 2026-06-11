# Research: sources/bpf-next/drivers/ssb/driver_gige.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/driver_gige.c`
- Purpose: SSB Gigabit Ethernet core driver that exposes an internal PCI bridge/controller view for the Broadcom GigE core.
- Important symbols: `ssb_gige_probe`, pseudo-PCI config accessors `ssb_gige_pci_read_config/write_config`, exported helpers `pdev_is_ssb_gige_core`, `ssb_gige_pcibios_plat_dev_init`, `ssb_gige_map_irq`.
- Dependencies/integration: registers as an SSB driver in `ssb_gige_init`; on probe it enables the SSB device, programs BAR0 through the internal config window, registers a `pci_controller`, and later integrates with `embedded.c` PCI fixup callbacks.
- ABI/hardware role: creates fixed IO and MMIO resources named `SSB_GIGE_IO_RES_NAME` and `SSB_GIGE_MEM_RES_NAME`; IRQ mapping is derived from the SSB MIPS IRQ plus offset 2.
- Risks: config space access assumes exactly one device/function on the synthetic bus; bridge setup is very hardware-specific. Write flush behavior is partially delegated to hardware and explicitly not IRQ-safe without manual reads.
- Study notes: this is a bridge-style driver, not a network driver. Follow how it feeds Linux PCI enumeration rather than netdev registration.
