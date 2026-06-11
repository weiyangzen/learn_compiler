# Research: sources/bpf-next/drivers/mfd/rdc321x-southbridge.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/rdc321x-southbridge.c`
- Purpose: simple PCI MFD driver for the RDC321x southbridge that exposes watchdog and GPIO children.
- Important symbols/config: static `rdc321x_wdt_resource[]` and `rdc321x_gpio_resources[]` describe IO-port windows; `rdc321x_gpio_pdata` carries `max_gpios`; both platform-data structs receive a backpointer to the owning `pci_dev`.
- Dependencies: PCI core, MFD core, and child headers from `<linux/mfd/rdc321x.h>`.
- Integration role: probe enables the PCI device, records `pdev` into watchdog/GPIO platform data, and registers two child devices with fixed IO resources.
- Risks: platform data objects are static globals, so multiple devices would share mutable state; the driver assumes fixed legacy IO port locations from header macros rather than discovering BARs dynamically.
- Study notes: this is minimal glue only; the interesting device-specific logic lives in the child watchdog/GPIO drivers.
