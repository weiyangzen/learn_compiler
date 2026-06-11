# Research: sources/bpf-next/drivers/misc/lan966x_pci.c

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/lan966x_pci.c`
- Purpose: PCI wrapper for Microchip LAN966x that creates a one-IRQ domain, loads an embedded DT overlay, and populates platform devices from that overlay.
- Important symbols:
  - Interrupt controller object: `struct pci_dev_intr_ctrl`.
  - IRQ plumbing: `pci_dev_create_intr_ctrl()`, `pci_dev_irq_handler()`, `pci_dev_irq_domain_ops`.
  - Overlay handling: `lan966x_pci_load_overlay()`, `lan966x_pci_unload_overlay()`.
  - Probe path: `lan966x_pci_probe()` validates `of_node`, enables PCI, sets up IRQ control, applies DT overlay, then `of_platform_default_populate()`.
- Dependencies/integration:
  - Requires dynamically created OF nodes for PCI devices (`CONFIG_PCI_DYNAMIC_OF_NODES` context).
  - Consumes embedded `__dtbo_lan966x_pci_*` symbols produced by the build.
  - Child devices come entirely from the overlay-driven platform population.
- Risks:
  - Driver hard-fails if no usable `of_node` exists, even if PCI enumeration succeeded.
  - IRQ domain only maps a single hardware interrupt (`hw=0`), so overlay children must fit that model.
  - Cleanup relies on overlay removal and platform depopulation staying aligned.
- Study notes:
  - This file is a PCI-to-device-tree bridge, not a functional LAN966x datapath implementation.
  - The DT overlay is central; without it, there are no populated child devices.
