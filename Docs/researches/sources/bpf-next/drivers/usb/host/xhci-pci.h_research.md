# Research: sources/bpf-next/drivers/usb/host/xhci-pci.h

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-pci.h`
- Purpose: public interface for shared PCI probe/remove helpers used by the Renesas wrapper.
- Important symbols/config: declarations for `xhci_pci_common_probe()` and `xhci_pci_remove()`.
- Dependencies: `struct pci_dev` and `struct pci_device_id`.
- Integration role: separates generic PCI glue from firmware-specialized frontends.
- Risks: none visible.
- Study notes: extremely small API surface; the implementation detail stays in `xhci-pci.c`.
