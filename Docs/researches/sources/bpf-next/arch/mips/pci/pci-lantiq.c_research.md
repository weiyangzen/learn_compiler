# Research: sources/bpf-next/arch/mips/pci/pci-lantiq.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-lantiq.c`
Purpose: Lantiq XWAY PCI host controller driver using DT/platform-driver probing. Key symbols: register definitions for bus arbitration/BAR mapping, globals `ltq_pci_mapped_cfg` and `ltq_pci_membase`, `ltq_calc_bar11mask()`, `ltq_pci_startup()`, and `ltq_pci_probe()`. Dependencies: platform device/clock/GPIO/OF PCI range helpers plus config-space accessors declared in `pci-lantiq.h`. Integration role: configures clocks, reset GPIO, arbiter, BAR windows, IRQ routing, then loads DT ranges into a `pci_controller` and registers it. Risks/study notes: clock enable/disable path is old-style and probe ignores `ltq_pci_startup()` return value; BAR11 mask depends on runtime RAM size and endian-swap is forcibly enabled for TX/RX.
