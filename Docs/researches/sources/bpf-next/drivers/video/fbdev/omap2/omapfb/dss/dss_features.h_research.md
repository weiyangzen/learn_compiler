# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dss_features.h

Source group: `group-003492-30035d011354`
Grouped report: `Docs/researches/groups/group-003492-30035d011354_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dss_features.h`
- Purpose: declarations and enums for the DSS feature system.
- Defines sizing constants used broadly in the subsystem: `MAX_DSS_MANAGERS`, `MAX_DSS_OVERLAYS`, `MAX_DSS_LCD_MANAGERS`, and `MAX_NUM_DSI`.
- `enum dss_feat_id` is the main capability/quirk namespace consumed through `dss_has_feature()`. It covers manager availability, clock routing, DSI quirks, HDMI behavior, overlay handling, and buffer/FIFO-related features.
- `enum dss_feat_reg_field` names abstract register-field IDs, allowing SoC-specific bit positions to live in `dss_features.c`.
- `enum dss_range_param` names numeric limits such as DSS FCK, DSIPLL LP divisor, DSI FCK, downscale, and line width.
- Integration role: this header decouples feature consumers from SoC tables, but the enums are effectively a stable internal ABI between all DSS source files.
