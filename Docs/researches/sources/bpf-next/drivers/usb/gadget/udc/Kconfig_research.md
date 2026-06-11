# Research: sources/bpf-next/drivers/usb/gadget/udc/Kconfig

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/Kconfig`
- Purpose: Kconfig menu for USB peripheral controller (UDC) drivers, documenting supported hardware and their dependencies.
- Important symbols/config: top-level menu enumerates many integrated and discrete UDCs; notable relationships include `USB_SNP_CORE` selected by AMD/plat Synopsys variants, `USB_PXA25X_SMALL` auto-defaulting based on chosen gadget drivers, and nested `source` includes for `bdc`, `aspeed-vhub`, and `cdns2`.
- Dependencies/integration: this is the selection layer binding platform architecture options, DMA/OF/PCI dependencies, and libcomposite requirements to specific controller objects built in `udc/Makefile`.
- Risks: several help texts explicitly note that building a UDC as module forces gadget drivers to also be modular; default/selected options can subtly change memory footprint or driver availability.
- Study notes: useful for understanding why specific controller objects appear in the build and which subsystems gate them.
