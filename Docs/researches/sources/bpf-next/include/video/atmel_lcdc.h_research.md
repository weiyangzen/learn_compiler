# Research: sources/bpf-next/include/video/atmel_lcdc.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/video/atmel_lcdc.h`
Purpose: register map, bitfields, and platform data for Atmel LCDC framebuffer drivers. Key pieces are `atmel_lcdfb_pdata` and the large register/bit macro set; risk is that this header assumes several external kernel types (`fb_monspecs`, `list_head`) and encodes hardware programming directly via macros.
