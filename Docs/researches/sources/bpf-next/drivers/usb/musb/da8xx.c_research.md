# Research: sources/bpf-next/drivers/usb/musb/da8xx.c

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/musb/da8xx.c`
- Purpose: DA8xx/OMAP-L1x MUSB glue layer, handling wrapper interrupts, PHY/clock setup, OTG polling, child-device registration, and optional CPPI41 DMA hookup.
- Important symbols:
  - Register definitions for DA8xx USB wrapper.
  - OTG polling timer `otg_timer()` and idle helper `da8xx_musb_try_idle()`.
  - IRQ handler `da8xx_musb_interrupt()`.
  - Platform ops `da8xx_ops`.
  - Probe/remove and PM ops.
- Dependencies/integration:
  - Wraps `musb-hdrc` as a child platform device using `musb_hdrc_platform_data`.
  - Depends on generic PHY, generic USB PHY registration, optional CPPI41 DMA controller creation.
  - Uses OF auxdata to populate `"cppi41-dmaengine"`.
- Risks:
  - OTG behavior relies on polling because hardware lacks adequate ID/VBUS signaling.
  - VBUS error handling uses timing-sensitive workarounds.
  - Runtime role/state logic is spread across timer and interrupt paths.
- Study notes:
  - `MUSB_PRESERVE_SESSION` and `MUSB_DA8XX` quirks are surfaced via platform ops.
  - `get_vbus_power()` converts optional regulator current limit into MUSB power units.
