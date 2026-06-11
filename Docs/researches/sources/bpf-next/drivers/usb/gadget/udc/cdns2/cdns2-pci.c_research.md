# Research: sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-pci.c

Source group: `group-003424-2f4d927ac952`
Grouped report: `Docs/researches/groups/group-003424-2f4d927ac952_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-pci.c`
- Purpose: PCI glue for the Cadence gadget controller. It validates the PCI function/class, enables the device, maps BAR 0, fills a `cdns2_device`, and hands off to `cdns2_gadget_init()`.
- Important symbols: `cdns2_pci_probe()`, `cdns2_pci_remove()`, suspend/resume wrappers, `cdns2_pci_ids`, `cdns2_pci_driver`. Probe hardcodes `eps_supported = 0x000f000f` and 16 KB TX/RX on-chip buffers.
- Dependencies: PCI managed-resource APIs (`pcim_enable_device`, `devm_ioremap`, `devm_request_mem_region`), runtime PM, and the Cadence internal header.
- Integration role: minimal transport layer between PCI enumeration and the controller-specific gadget core. All real USB behavior is delegated to `cdns2_gadget_init/remove/suspend/resume`.
- Risks: the glue assumes a specific PCI function layout (`devfn == 0`, device class `PCI_CLASS_SERIAL_USB_DEVICE`) and fixed endpoint/buffer capabilities instead of discovering them from hardware. Resume always passes `hibernated = 1` to `cdns2_gadget_resume()`, so that semantic matters.
- Study notes: this file is useful mostly for platform assumptions and power-management entry points, not transfer logic.
