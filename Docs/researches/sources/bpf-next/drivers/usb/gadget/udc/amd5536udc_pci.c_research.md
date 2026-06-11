# Research: sources/bpf-next/drivers/usb/gadget/udc/amd5536udc_pci.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/amd5536udc_pci.c`
- Purpose: PCI front-end for the AMD5536 UDC, handling BAR mapping, IRQ setup, DMA pool init, and handoff to the shared core driver.
- Important symbols/config: singleton `static struct udc *udc`; `udc_pci_probe()` allocates `struct udc`, enables PCI, maps BAR0, requests IRQ, initializes register pointers, optionally sets up DMA pools, and calls `udc_probe(dev)`; `udc_pci_remove()` unregisters the gadget UDC and tears everything down.
- Dependencies/integration: depends on `amd5536udc.h` declarations and on core functions such as `udc_probe()`, `udc_remove()`, `init_dma_pools()`, `free_dma_pools()`, and `udc_irq()`; registers as a normal `pci_driver`.
- Risks: explicitly enforces one-device-only via global `udc`; remove path warns if a gadget driver is still attached; DMA alignment caveat in comments is operationally important for gadget clients using DMA mode.
- Study notes: good example of split controller design where bus glue is separate from reusable core logic.
