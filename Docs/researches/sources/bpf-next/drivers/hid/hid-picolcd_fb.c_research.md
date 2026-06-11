# Research: sources/bpf-next/drivers/hid/hid-picolcd_fb.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-picolcd_fb.c`
- Purpose: framebuffer implementation for the PicoLCD graphics display, including format conversion and deferred tile-based updates over HID reports.
- Important symbols/config: hard-coded display geometry is `256x64`, 1bpp logical framebuffer with optional 8bpp grayscale user mode. `picolcd_fb_send_tile()` emits one tile via `REPORT_LCD_CMD_DATA` plus `REPORT_LCD_DATA`; `picolcd_fb_update_tile()` converts framebuffer memory into device-native vertical-tile bytes. Sysfs attr `fb_update_rate` controls deferred I/O cadence up to `PICOLCDFB_UPDATE_RATE_LIMIT`.
- Dependencies/integration: initialized from core via `picolcd_init_framebuffer()`, linked to optional LCD/backlight class devices, and refreshed/reset from PM and debugfs paths.
- Risks/study notes: `u8 tdata[64]` in `picolcd_fb_update_tile()` is shifted/ORed without visible initialization, so correctness depends on stack contents unless zeroed elsewhere; this is the first code path to scrutinize. Update throttling uses `hid_hw_wait()` when approaching FIFO depth, which protects transport pressure but can stall deferred work.
