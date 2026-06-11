# Research: sources/bpf-next/drivers/video/fbdev/sh_mobile_lcdcfb.h

Source group: `group-003498-f78286380600`
Grouped report: `Docs/researches/groups/group-003498-f78286380600_research.md`

## `sources/bpf-next/drivers/video/fbdev/sh_mobile_lcdcfb.h`
- Purpose: shared internal definitions for the SH Mobile LCDC driver, mainly per-channel register indices, entity callbacks, and `struct sh_mobile_lcdc_chan`.
- Important symbols/config:
  - Channel register index enum ending at `NR_CH_REGS`; these index the per-channel offset tables in the `.c` file.
  - `PALETTE_NR` pseudo-palette size.
  - `struct sh_mobile_lcdc_entity_ops` and `struct sh_mobile_lcdc_entity` for optional attached display/transmitter devices.
  - `struct sh_mobile_lcdc_chan` carries runtime channel state: register bank selection, framebuffer memory, format/colorspace, pan offsets, waitqueue/completion for frame end/vsync, deferred-I/O state, backlight pointer, and cached display mode.
- Dependencies: fbdev types, completion/waitqueue/mutex primitives, DMA address type, and external config structs such as `sh_mobile_lcdc_chan_cfg` from other headers.
- Integration role: this is the contract between the implementation file and any companion code using channel/entity state; `struct sh_mobile_lcdc_chan` is the main per-display object stored in `fb_info->par`.
- Risks:
  - `enabled` stores raw `LDCNT2R` bit values, not a boolean.
  - Several fields (`display`, `format`, `blank_status`, `use_count`) are shared across IRQ, fbdev, and PM paths; misuse would create subtle state bugs.
- Study notes: most higher-level behavior in the `.c` file is just populating and consuming this struct. The waitqueue/completion members explain the IRQ synchronization model.
