# Research: sources/bpf-next/drivers/gpu/drm/radeon/evergreen_reg.h

Source group: `group-001778-3dc1fd22f48b`
Grouped report: `Docs/researches/groups/group-001778-3dc1fd22f48b_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/evergreen_reg.h`
- Purpose: register and bitfield definitions for Evergreen-family display, HDMI/DP, cursor, LUT, VGA, audio PLL, and related blocks.
- Important symbols/configuration: defines base addresses and field encoders for GRPH surfaces (`EVERGREEN_GRPH_*`), cursor control (`EVERGREEN_CUR_*`), LUT registers, vline/status registers, CRTC offsets, HDMI/DIG/DP block offsets, and DP secondary stream/audio fields. It also exposes array-mode, bank width/height, tile split, and macro-tile aspect encodings used by other code.
- Dependencies: consumed by display, HDMI, cursor, and command-stream code through macros like `EVERGREEN_VLINE_START_END`, `EVERGREEN_DP_SEC_CNTL`, `EVERGREEN_HDMI_BASE`, and the GRPH tiling definitions.
- Integration role: this is ABI-critical hardware metadata. Other files treat these macros as the authoritative mapping from logical display/audio operations to MMIO register programming.
- Risks: all values are literal hardware encodings; a single wrong constant or shift breaks device programming with little type safety. Multiple blocks are repeated per CRTC/DIG/DP lane via offsets, so offset misuse is an easy source of bugs.
- Study notes: read in block groups rather than linearly. The CRTC/DIG/DP offset macros are especially important for understanding how one implementation services up to six display pipelines.
