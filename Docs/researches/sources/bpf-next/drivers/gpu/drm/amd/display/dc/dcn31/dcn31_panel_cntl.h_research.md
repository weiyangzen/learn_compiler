# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_panel_cntl.h

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_panel_cntl.h`
- Purpose: Minimal DCN31 panel control declaration.
- Important symbols: `MIN_DEBUG_FREQ_HZ`, `MAX_DEBUG_FREQ_HZ`, `struct dcn31_panel_cntl { struct panel_cntl base; }`, and `dcn31_panel_cntl_construct()`.
- Dependencies/integration: DCN31 relies on DMUB rather than per-generation register tables, so the header is much thinner than DCN301’s.
- Risks/study notes: Most state lives in the inherited `panel_cntl` and DMUB payloads; this file mainly signals the architecture shift from direct MMIO to firmware-mediated control.
