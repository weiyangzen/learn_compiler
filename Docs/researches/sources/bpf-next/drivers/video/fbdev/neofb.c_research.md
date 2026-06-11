# Research: sources/bpf-next/drivers/video/fbdev/neofb.c

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/neofb.c`
- Purpose: full PCI fbdev driver for NeoMagic chips, handling mode validation/programming, panel detection/centering/stretching, MMIO/VRAM mapping, blanking, panning, colormap, and optional acceleration on NM2200+.
- Important symbols/config: module params `internal`, `external`, `libretto`, `nostretch`, `nopciburst`, `mode_option`; BIOS mode lookup tables `bios8/16/24`; mode/clock helpers `neoFindMode()`, `neoCalcVCLK()`, `vgaHWInit()`; lifecycle `neofb_probe()`, `neo_map_mmio()`, `neo_scan_monitor()`, `neo_init_hw()`, `neo_map_video()`, `register_framebuffer()`.
- Dependencies: fbdev core, PCI, VGA helper API (`vga_wcrt`, `save_vga`, etc.), `video/neomagic.h` register/struct definitions, optional Toshiba SMM backlight path under `CONFIG_TOSHIBA`, generic software fallbacks `cfb_*`.
- Integration role: owns hardware mode setting and exposes `fb_ops` with open/release, `fb_check_var`, `fb_set_par`, blank, pan, and acceleration dispatch. It preserves/restores VGA state across opens and picks acceleration only for later chip generations.
- Risks: extensive raw register programming with many chipset-specific masks; multiple “FIXME/NOT_DONE/guessed values” paths, especially 32bpp; monitor/panel logic is heuristic and can reject modes that might work externally; some delays are hard-coded (`mdelay(200)`); resource cleanup is manual and easy to regress.
- Study notes: the main control path is `neofb_check_var()` -> `neofb_set_par()`; acceleration is isolated in `neo2200_*`; panel policy lives in `neo_scan_monitor()` plus the `PanelDispCntl*` fields; `fb_find_mode()` result is constrained by detected panel size and VRAM.
