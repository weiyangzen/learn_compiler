# Research: sources/bpf-next/drivers/usb/gadget/udc/amd5536udc.h

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/amd5536udc.h`
- Purpose: register map, bitfields, descriptor layouts, driver-private structs, and helper macros for the AMD5536/Synopsys-based UDC core.
- Important symbols/config: extensive register offsets and masks (`UDC_DEVCFG_*`, `UDC_EPCTL_*`, DMA descriptor status fields), request/device structs (`udc_request`, `udc_ep`, `udc`), module params (`use_dma`, `use_dma_ppb`, `use_dma_ppb_du`, `use_fullspeed`), and bitfield macros `AMD_ADDBITS`, `AMD_GETBITS`, `AMD_BIT`.
- Dependencies/integration: consumed by platform/PnP glue and the core controller implementation not shown here; embeds both PCI-specific and generic device fields, plus extcon/PHY support hooks.
- Risks: hardware-programming headers like this encode controller ABI directly, so wrong masks/offsets are catastrophic; `__attribute__((packed/aligned))` layout matters for DMA descriptors; many global module params alter DMA mode and speed behavior.
- Study notes: understand `struct udc`/`struct udc_ep` and the DMA descriptor bitfields first; they define the vocabulary for the unseen core implementation.
