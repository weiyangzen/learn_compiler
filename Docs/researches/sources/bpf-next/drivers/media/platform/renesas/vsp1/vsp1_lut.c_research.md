# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_lut.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_lut.c`
This implements the 1D LUT block, closely mirroring CLU but with a 256-entry table written into a DL body and injected per frame through `lut_configure_frame()`. Key symbols are `V4L2_CID_VSP1_LUT_TABLE`, `lut_set_table()`, the body pool, and `VI6_LUT_CTRL`; integration depends on the display-list machinery, and the same visible risk as CLU applies: `lut_s_ctrl()` ignores the return value of `lut_set_table()`.
