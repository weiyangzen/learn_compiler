# Research: sources/bpf-next/drivers/video/fbdev/fm2fb.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/fm2fb.c`
Zorro fbdev driver for the BSC FrameMaster II / Rainbow II truecolor boards, with fixed PAL/NTSC mode tables and very small runtime control (`blank`, pseudo-palette programming). Important symbols are the `FRAMEMASTER_*` control bits, the `fb_var_modes[]` mode list, `fm2fb_probe()`, and `fm2fb_setup()` option parsing (`pal`/`ntsc`). Dependencies are Zorro bus APIs and Amiga MMIO; visible risks are that the EBU color-bar initialization writes through `fb_fix.smem_start` rather than the ioremap’d `screen_base`, and the code comments explicitly say NTSC is “not supported yet” even though an NTSC mode is exposed.
