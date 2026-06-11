# Research: sources/bpf-next/drivers/video/fbdev/platinumfb.c

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/platinumfb.c`
- Purpose: PowerMac “platinum” framebuffer driver that selects a Macintosh video mode, programs timing/DAC registers, and exposes a legacy fbdev interface.
- Important symbols/configuration: boot-time defaults `default_vmode`/`default_cmode`; private state `struct fb_info_platinum`; mode selection path `platinum_var_to_par()`; hardware programming via `platinum_set_hardware()` and `set_platinum_clock()`; monitor detection via `read_platinum_sense()`.
- Dependencies: `macmodes.h`, `platinumfb.h` timing tables, NVRAM helpers, OF resource APIs, and direct MMIO/DAC accessors.
- Integration role: bridges Macintosh mode abstractions (`mac_var_to_vmode`, `mac_vmode_to_var`) to the Platinum controller’s hardcoded register tables.
- Risks: large amounts of magic register programming and fixed physical assumptions such as `cmap_regs_phys = 0xf301b000`; probe failure cleanup is asymmetric and can leak reserved regions; VRAM sizing is done by destructive probe writes into framebuffer banks.
- Study notes: startup policy is NVRAM mode if valid, otherwise monitor-sense fallback, then reduced color depth until the mode fits detected VRAM; `platinumfb_set_par()` adjusts framebuffer base and line length using table-specific offsets.
