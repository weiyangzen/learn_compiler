# Research: sources/bpf-next/drivers/video/fbdev/savage/savagefb_driver.c

Source group: `group-003497-aafdcad2e3ec`
Grouped report: `Docs/researches/groups/group-003497-aafdcad2e3ec_research.md`

## `sources/bpf-next/drivers/video/fbdev/savage/savagefb_driver.c`
- Purpose: main Savage PCI framebuffer driver, covering chipset detection, MMIO/video mapping, register save/restore, mode validation/derivation, optional accel setup, DDC-driven mode selection, and PM.
- Important logic: `savage_init_fb_info()` maps PCI IDs to internal chipset families and capabilities; `savage_init_hw()` probes VRAM/MCLK/display type and sets wait/COB parameters; `savagefb_check_var()` validates modes against monspecs/modelist/panel size/memory; `savagefb_decode_var()` and `savagefb_set_par_int()` build and apply a full register image; open/release save and restore VGA plus Savage extended state.
- Dependencies/integration/risk: depends on PCI, raw VGA/MMIO access, optional I2C and accel submodules, fb mode database helpers, and heavy per-chip magic values copied from XFree86-era knowledge. Main risks are opaque register programming, error-path oddities (`fb_alloc_cmap(&info->cmap, 0, 0)` used as cleanup), partial BIOS/state assumptions, and suspend/resume correctness around MMIO re-enable and saved `pm_state`.
