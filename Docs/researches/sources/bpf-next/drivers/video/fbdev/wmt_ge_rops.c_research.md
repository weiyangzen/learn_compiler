# Research: sources/bpf-next/drivers/video/fbdev/wmt_ge_rops.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/fbdev/wmt_ge_rops.c`
- Purpose: standalone WonderMedia Graphics Engine raster-op driver exporting accelerated `fillrect`, `copyarea`, and `sync` helpers to fbdev clients.
- Important symbols/config: global `regbase`; register offsets for command/depth/source/dest/status; `pixel_to_pat()` expands logical pixels to hardware pattern words; exported APIs `wmt_ge_fillrect()`, `wmt_ge_copyarea()`, `wmt_ge_sync()`.
- Dependencies: fbdev operation callbacks, platform resource mapping, and a matching DT node `compatible = "wm,prizm-ge-rops"`.
- Integration role: other fb drivers can wire these helpers into `fb_ops`; probe enables the single GE block and stores the MMIO base globally.
- Risks: only one engine instance is supported (`regbase` singleton); ops trust `regbase` exists and the fb format matches limited depth cases; `sync()` busy-waits up to 5,000,000 loops and returns `-EBUSY` on timeout.
- Study notes: depth encoding differs between `fillrect` and `copyarea`; `ROP_XOR` maps to `0x5a`, normal copy/fill to `0xf0`/`0xcc`.
