# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-cam.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-cam.c`
Purpose: simple MT8183 camera subsystem gate registration. Important symbols/config: one set/clear/status bank defines gates for larbs, CAM core, CAMTG, SENINF, CAMSV instances, CCU, and a DFP/VAD clock, all parented by `cam_sel`. Dependencies/integration: bound through `mediatek,mt8183-camsys`; it relies on the main MT8183 driver to expose `cam_sel`. Risks/study notes: because every gate shares the same parent, rate issues here almost always originate upstream in topckgen.
