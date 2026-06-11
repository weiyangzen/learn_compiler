# Research: sources/bpf-next/drivers/video/fbdev/imxfb.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/imxfb.c`
- Purpose: Freescale i.MX1/i.MX21 LCD controller fbdev driver with devicetree-driven mode selection, DMA-backed framebuffer allocation, palette handling, and LCD power/contrast hooks.
- Important symbols/configuration: LCDC register offsets/bitfields; `struct imx_fb_videomode` adds controller PCR metadata to `fb_videomode`; `struct imxfb_info` carries clocks, regulator, mode list, and controller state; `imxfb_check_var()` computes `PCR_PCD`/pixel format from DT and clock rate; `imxfb_activate_var()` writes controller registers.
- Dependencies: platform bus, DT display timing parsing, clocks, regulator, DMA API, lcd class device, fbdev core.
- Integration role: one-mode fb driver for on-chip LCDC. Probe reads a `display` phandle, allocates WC framebuffer memory, initializes fb info, registers a `lcd_device`, and enables the controller.
- Risks/study notes: `imxfb_check_var()` largely overwrites the requested mode with the DT/native mode; this is not a general multi-mode driver. No interrupt/error recovery is implemented even though underrun/status bits are defined. Panel type affects both RGB layout and acceptable left-margin encoding.
