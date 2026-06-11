# Research: sources/bpf-next/drivers/usb/musb/sunxi.c

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/sunxi.c`
- Purpose: Allwinner sunxi glue layer with custom register-layout translation, extcon-driven host/device switching, PHY power/mode management, and platform instantiation of the common `musb-hdrc`.
- Important symbols: `struct sunxi_glue`; workqueue `sunxi_musb_work()` handles host-mode pending changes, VBUS/PHY power, and deferred `phy_set_mode()`; custom accessors `sunxi_musb_readb/writeb/readw/writew`, `sunxi_musb_fifo_offset()`, `sunxi_musb_ep_offset()`, `sunxi_musb_busctl_offset()` implement the nonstandard register map; platform ops include `set_mode`, `recover`, `set_vbus`, and reset hooks; per-compatible `sunxi_musb_cfg` selects endpoint count and quirks.
- Dependencies: extcon, PHY framework, generic USB PHY registration, clocks/resets/SRAM, DT `dr_mode`, compatible match data, and the common MUSB core.
- Integration role: adapts a nonstandard sunxi MUSB block to the common driver by overriding register I/O and by managing role/PHY behavior outside the core.
- Risks: global `sunxi_musb` means the accessor model is effectively singleton; runtime PM is intentionally bypassed; absent testmode and partial configdata emulation can surprise generic code; workqueue-based host/mode changes are required because PHY operations may sleep.
- Study notes: this is the clearest example of why `musb_io` exists; compare its accessor overrides with `musb_io.h` and `musb_regs.h` to see how the common code stays platform-agnostic.
