# Research: sources/bpf-next/drivers/usb/musb/Kconfig

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/musb/Kconfig`
- Purpose: Build-time configuration for Mentor Inventra MUSB core, role mode, glue layers, and DMA backend selection.
- Important configuration:
  - Top-level: `USB_MUSB_HDRC`.
  - Mode choice: `USB_MUSB_HOST`, `USB_MUSB_GADGET`, `USB_MUSB_DUAL_ROLE`.
  - Platform glue: `USB_MUSB_SUNXI`, `USB_MUSB_DA8XX`, `USB_MUSB_TUSB6010`, `USB_MUSB_OMAP2PLUS`, `USB_MUSB_DSPS`, `USB_MUSB_UX500`, `USB_MUSB_JZ4740`, `USB_MUSB_MEDIATEK`, `USB_MUSB_POLARFIRE_SOC`.
  - DMA: `MUSB_PIO_ONLY`, `USB_INVENTRA_DMA`, `USB_TI_CPPI41_DMA`, `USB_TUSB_OMAP_DMA`, `USB_UX500_DMA`.
- Dependencies/integration:
  - Encodes role/build constraints, e.g. gadget/dual-role require DMA support on several platforms.
  - Selects required PHY, role-switch, SRAM, DMA helpers per SoC.
- Risks:
  - Feature matrix is nontrivial; many source paths assume Kconfig guaranteed a matching DMA backend or role capability.
- Study notes:
  - `USB_MUSB_POLARFIRE_SOC` force-selects dual-role.
  - `USB_INVENTRA_DMA` covers OMAP2+, MediaTek, JZ4740, PolarFire.
