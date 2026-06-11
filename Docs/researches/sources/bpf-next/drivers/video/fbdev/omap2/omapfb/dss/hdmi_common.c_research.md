# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_common.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_common.c`
- Purpose: shared HDMI helpers for DT lane parsing and ACR (`N`/`CTS`) computation.
- Important symbols: `hdmi_parse_lanes_of()` and `hdmi_compute_acr()`.
- Dependencies: OF property APIs, `hdmi_phy_parse_lanes()`, and shared HDMI types.
- Integration role: reusable glue for both HDMI4/5 driver generations; lane parsing feeds PHY setup, and ACR calculation feeds both audio config paths.
- Risks: `deep_color` is hardcoded to `100`, so the “deep color correction” path is effectively dead in this subset; `CTS` arithmetic uses integer math and assumes supported sample rates only.
- Study notes: ACR code is spec-driven and keyed entirely by sample frequency and pixel clock; callers must supply valid IEC-60958-derived sample rates.
