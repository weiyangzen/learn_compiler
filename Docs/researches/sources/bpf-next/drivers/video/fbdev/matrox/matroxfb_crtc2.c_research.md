# Research: sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_crtc2.c

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/matroxfb_crtc2.c`
Purpose: auxiliary dual-head framebuffer driver for the Matrox CRTC2 path, exposing a second `fb_info` backed by reserved VRAM and programmable output routing. Important symbols: `struct matroxfb_dh_fb_info` usage, `matroxfb_dh_set_par()`, `matroxfb_dh_restore()/disable()`, `matroxfb_dh_ioctl()`, registration helpers, and the plugin `crtc2` driver. Dependencies/integration: plugs into the base driver via `matroxfb_register_driver()`, shares MMIO/VRAM with the primary device, reuses DAC global init/restore, and exposes some of the same Matrox-specific ioctls for output control. Risks/study notes: memory reservation can “borrow” VRAM from the primary head, output ownership rules are enforced in ioctl paths rather than centrally, and only 16/32bpp modes are accepted.
