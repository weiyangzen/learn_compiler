# Research: sources/bpf-next/drivers/usb/musb/mpfs.c

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/musb/mpfs.c`
- Purpose: Microchip PolarFire SoC MUSB glue layer with child-device creation, OTG polling, generic USB PHY registration, and optional Inventra DMA.
- Important symbols:
  - FIFO config `mpfs_musb_mode_cfg` and `mpfs_musb_hdrc_config`.
  - VBUS/session helper `mpfs_musb_set_vbus()`.
  - OTG timer and interrupt handler `mpfs_musb_interrupt()`.
  - Platform ops `mpfs_ops`.
- Dependencies/integration:
  - Creates `musb-hdrc` child device and synthetic `usb_phy`.
  - Uses `devm_usb_get_phy()` during `mpfs_musb_init()`.
  - Optional Inventra DMA backend via `musbhs_dma_controller_create`.
- Risks:
  - `mpfs_remove()` calls `usb_phy_generic_unregister(pdev)` instead of unregistering the stored PHY device; visible code suggests a likely bug.
  - OTG relies on polling, similar to DA8xx.
  - Clock/child/PHY teardown ordering needs care.
- Study notes:
  - Defaults missing `dr_mode` to OTG.
  - Uses 39-bit coherent DMA mask on child device.
