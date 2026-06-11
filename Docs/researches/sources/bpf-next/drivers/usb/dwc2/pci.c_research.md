# Research: sources/bpf-next/drivers/usb/dwc2/pci.c

Source group: `group-003409-85fd72afa573`
Grouped report: `Docs/researches/groups/group-003409-85fd72afa573_research.md`

## `sources/bpf-next/drivers/usb/dwc2/pci.c`
- Purpose: PCI glue that instantiates the core DWC2 platform driver on PCI-backed hardware and registers a generic USB PHY companion.
- Important symbols: `struct dwc2_pci_glue` stores child platform devices; `dwc2_pci_probe()` enables the PCI function, registers a generic PHY, allocates a `platform_device` named `"dwc2"`, populates MEM and IRQ resources from BAR0 / `pci->irq`, and stores glue state; `dwc2_pci_remove()` unregisters both child devices.
- Configuration relevance: bound through `dwc2_pci_ids` exported from `params.c`; module name is `dwc2-pci`. It assumes the actual functionality lives in the common platform driver.
- Dependencies: PCI core (`pcim_enable_device`, BAR helpers), platform device core, USB generic PHY registration, and the shared DWC2 core driver probed as a child platform device.
- Integration role: adapts PCI-enumerated DWC2 hardware into the same codepath used by non-PCI platforms. This keeps most initialization in `platform.c` and `core` code rather than duplicating it.
- Risks: resource setup is intentionally minimal: BAR0 only, shared IRQ handed through unchanged, generic PHY is unconditional. Fail paths must balance `platform_device_put()` and `usb_phy_generic_unregister()`.
- Study notes: this file is small by design; the interesting behavior is not here but in how it reuses the `"dwc2"` platform driver entry.
