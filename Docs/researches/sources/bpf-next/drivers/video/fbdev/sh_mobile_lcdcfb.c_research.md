# Research: sources/bpf-next/drivers/video/fbdev/sh_mobile_lcdcfb.c

Source group: `group-003498-f78286380600`
Grouped report: `Docs/researches/groups/group-003498-f78286380600_research.md`

## `sources/bpf-next/drivers/video/fbdev/sh_mobile_lcdcfb.c`
- Purpose: full fbdev driver for the SuperH Mobile LCDC. It owns MMIO register programming, IRQ handling, clock/runtime PM, panel/system-bus sequencing, main/sub LCD channels, optional HDMI/transmitter hookup, backlight control, deferred-I/O refresh, and up to four hardware overlays.
- Important symbols/config:
  - Register helpers: `lcdc_write*()`, `lcdc_read*()`, `lcdc_wait_bit()`, `banked()`, `SIDE_B_OFFSET`, `MIRROR_OFFSET`.
  - Core state: `struct sh_mobile_lcdc_priv`, `struct sh_mobile_lcdc_overlay`, local `struct sh_mobile_lcdc_format_info`.
  - Format handling: `sh_mobile_format_infos[]`, `sh_mobile_format_info()`, `sh_mobile_format_fourcc()`.
  - Start/stop path: `sh_mobile_lcdc_start()`, `__sh_mobile_lcdc_start()`, `sh_mobile_lcdc_stop()`, `sh_mobile_lcdc_start_stop()`.
  - Overlay control: `sh_mobile_lcdc_overlay_setup()`, overlay sysfs attrs `overlay_alpha/mode/position/rop3`.
  - FB ops split cleanly between main channel (`sh_mobile_lcdc_ops`) and overlay FBs (`sh_mobile_lcdc_overlay_ops`).
- Dependencies: Linux fbdev core, DMA-coherent memory, scatterlist/deferred I/O, V4L2 FOURCC/color spaces, backlight, clk, PM runtime, platform resources, IRQs, and platform data/types from `<video/sh_mobile_lcdc.h>` plus local channel definitions from `sh_mobile_lcdcfb.h`.
- Integration role: platform driver `sh_mobile_lcdc_fb`. `probe()` validates platform data, maps registers, requests IRQ, initializes enabled channels from `pdata->ch[]`, optionally binds transmitter/backlight, allocates DMA-backed framebuffers, initializes overlays from `pdata->overlays[]`, starts hardware, then registers framebuffer devices.
- Risks:
  - Clock refcounting is non-obvious: `hw_usecnt` starts at `-1`, `clk_on()` uses `atomic_inc_and_test()`, `clk_off()` checks `atomic_sub_return() == -1`; correctness depends on strict pairing.
  - Multiple busy-wait loops (`lcdc_wait_bit()`, power-state waits) have no timeout, so bad hardware state can hang.
  - Overlay/channel panning for YUV assumes specific semi-planar layout with chroma plane directly after luma.
  - Dual-channel mode forces a shared FOURCC via `forced_fourcc`; mismatched userspace requests are rejected.
  - Overlay state changes from sysfs directly reprogram hardware without visible locking.
  - `probe()` assigns every overlay to `priv->ch[0]`, so overlays are effectively tied to the first enabled channel here.
- Study notes: the file is easiest to read as four layers: register access/PM, panel transfer helpers, format+geometry calculation, then fbdev-facing policy. Track one refresh path end-to-end: `fb_pan_display`/deferred-I/O -> address/register update -> IRQ/vsync/frame-end completion.
