# Research: sources/bpf-next/drivers/mfd/ls2k-bmc-core.c

Source group: `group-002291-51cc664c6011`
Grouped report: `Docs/researches/groups/group-002291-51cc664c6011_research.md`

## `sources/bpf-next/drivers/mfd/ls2k-bmc-core.c`
Purpose: Loongson-2K BMC core driver that surfaces framebuffer and multiple IPMI regions, and implements PCIe/BMC reset recovery logic.

Important symbols/configuration:
- Resource layout carves BAR0 into one display region and five IPMI blocks.
- `ls2k_bmc_cells[]` creates `simple-framebuffer` plus five `ls2k-ipmi-si` children.
- `ls2k_bmc_save_pci_data()` and `ls2k_bmc_recover_pci_data()` snapshot and restore both BMC and parent bridge PCI config state.
- `ls2k_bmc_interrupt()` rate-limits reset handling using `last_jiffies`; work runs in `ls2k_bmc_events_fn()` and uses `stop_machine()` during recovery.
- `ls2k_bmc_parse_mode()` parses a framebuffer mode string from mapped BAR memory.

Dependencies/integration:
- Depends on PCI, MFD, framebuffer platform data, aperture helpers, ACPI GSI registration, raw MMIO to Loongson GPIO registers, VT console helpers.
- Recovery logic touches parent PCIe bridge extended capabilities and LS7A-specific registers.
- Child add uses BAR0 as the parent resource window via `pci_resource_n(dev, 0)`.

Risks:
- Heavy-handed recovery path: `stop_machine()` freezes all CPUs, so correctness and latency matter.
- GPIO IRQ acquisition uses `acpi_register_gsi()` because the GPIO driver lacks `to_irq`; this is platform-specific glue.
- Several delays and retry counts are empirical or board-specific.
- `ls2k_bmc_parse_mode()` assumes a specific memory-encoded bootloader string format.

Study notes:
- This is more than an MFD enumerator; it owns a platform recovery mechanism for a disappearing PCIe endpoint.
- The framebuffer child is fed entirely from BAR memory rather than EDID/I2C discovery.
