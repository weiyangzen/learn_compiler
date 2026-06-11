# Research: sources/bpf-next/drivers/pci/controller/pci-rcar-gen2.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-rcar-gen2.c`
Renesas R-Car Gen2 internal PCI host driver for a built-in PCI bus/USB OHCI/EHCI device behind an AHB-PCI bridge. It is a small host implementation centered on fixed register programming rather than generic ECAM.

Important symbols/configuration: `struct rcar_pci` stores bridge MMIO, memory/config resources, and one IRQ. `rcar_pci_cfg_base()` maps only root-bus/function-0 accesses and only a few slots, reflecting fixed hardware layout. `rcar_pci_setup()` configures power/reset, AHB/PCI windows, arbiter, BARs, PCI command bits, and interrupt enables. Optional debug-only error IRQ support lives in `rcar_pci_err_irq()`/`rcar_pci_setup_errirq()`.

Dependencies/integration: uses runtime PM, platform resources, DT PCI host bridge resource parsing, and generic config read/write. The driver sets `PCI_REASSIGN_ALL_BUS`, initializes hardware, and then hands off to `pci_host_probe()`.

Risks: the config mapper only supports root bus and a narrow slot range; unsupported device topology would be invisible. Window sizing falls back to 256 MB with a warning for unknown DMA range sizes. Runtime PM is enabled/get-synced but this file shows no corresponding teardown path.

Study notes: the key thing to understand is the bridge window model: one PCI-AHB inbound window for system memory and one AHB-PCI outbound window for the built-in USB registers/config area. This is a fixed-function host, not a general multi-device RC.
