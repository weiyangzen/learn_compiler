# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.h

Source group: `group-001426-2e9302b25a1e`
Grouped report: `Docs/researches/groups/group-001426-2e9302b25a1e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.h`
- Purpose: constructor/probe declarations for DCE12 hardware sequencing.
- Important symbols:
  - `bool dce121_xgmi_enabled(struct dce_hwseq *hws);`
  - `void dce120_hw_sequencer_construct(struct dc *dc);`
- Dependencies/integration:
  - Exposes a hardware capability check (`xgmi`) in addition to constructor wiring.
- Risks:
  - Header guard comment ends with `__DC_HWSS_DCE112_H__`, which is likely a copy/paste typo, though the actual macro name is `__DC_HWSS_DCE120_H__`.
- Study notes:
  - Small header; the extra exported symbol shows DCE12 adds one reusable hardware query beyond simple construction.
