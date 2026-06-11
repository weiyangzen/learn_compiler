# Research: sources/bpf-next/drivers/usb/musb/mediatek.c

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/musb/mediatek.c`
- Purpose: MediaTek MUSB glue layer with bulk clock management, PHY/role switching, custom interrupt aggregation, and MediaTek-specific toggle register handling.
- Important symbols:
  - Wrapper regs: `USB_L1INTS`, `USB_L1INTM`, toggle registers.
  - Glue state struct `mtk_glue`.
  - Role-switch path: `mtk_otg_switch_set()`, `mtk_otg_switch_init()`.
  - IRQ path: `mtk_musb_interrupt()` plus `generic_interrupt()`.
  - Platform ops `mtk_musb_ops`.
- Dependencies/integration:
  - Registers generic `usb_phy`, gets `usb_phy` and generic PHY, then instantiates child `musb-hdrc`.
  - Uses runtime PM and bulk clocks.
  - Optional Inventra DMA via `musbhs_dma_controller_create_noirq`.
- Risks:
  - Error handling around role/PHY power transitions is thin; several `phy_power_on/off` calls ignore return values.
  - `mtk_musb_exit()` unconditionally calls `mtk_otg_switch_exit(glue)` even if port mode was not OTG.
  - Uses custom W1C interrupt clear helpers; wrong platform wiring would break ISR semantics.
- Study notes:
  - Toggle state is stored in dedicated MediaTek regs rather than standard CSR bits.
  - Mode selection can be overridden by Kconfig host/gadget-only builds despite DT `dr_mode`.
