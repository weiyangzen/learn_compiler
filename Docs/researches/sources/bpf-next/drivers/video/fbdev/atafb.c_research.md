# Research: sources/bpf-next/drivers/video/fbdev/atafb.c

Source group: `group-003478-4cbebe414315`
Grouped report: `Docs/researches/groups/group-003478-4cbebe414315_research.md`

## `sources/bpf-next/drivers/video/fbdev/atafb.c`
- Purpose: monolithic fbdev driver for Atari video hardware, selecting TT, ST(E), Falcon, or externally-described framebuffers at probe time and exposing one `fb_info`.
- Key symbols: `struct atafb_par` stores generic state plus a hardware-specific union; `struct fb_hwswitch` abstracts detect/encode/decode/set/pan/blank; `atafb_predefined[]` and `atafb_modedb[]` provide named/default modes; `atafb_setup*()` parses boot options like `external:`, `internal:`, `monitorcap:`, `R...`; `atafb_probe()` chooses a switch table and allocates/maps screen memory.
- Dependencies/integration: tightly coupled to Atari arch headers and MMIO globals (`shifter_*`, `videl`, `tt_palette`, `atari_stram_*`), Linux fb core, and low-level blit helpers from `atafb.h` plus `c2p.h`; platform init is `device_initcall(atafb_init)`.
- Risks: heavy global mutable state (`current_par`, `screen_base`, monitor flags), direct register pokes, complex Falcon timing math with retry loops, external-mode parsing via `simple_strtoul`, VBL-delayed Falcon mode switching, and no unload path.
- Study notes: trace `fb_check_var/fb_set_par` through `fbhw->decode_var()` and `encode_var()`, then compare hardware branches; Falcon mode generation and `falcon_vbl_switcher()` are the hardest logic.
