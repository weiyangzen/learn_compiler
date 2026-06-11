# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn301/dcn301_panel_cntl.h

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn301/dcn301_panel_cntl.h`
- Purpose: Declares DCN301 panel control register lists, field maps, and constructor.
- Important symbols: `DCN301_PANEL_CNTL_REG_LIST`, `DCN301_PANEL_CNTL_MASK_SH_LIST`, `DCN301_PANEL_CNTL_REG_FIELD_LIST`, and `struct dcn301_panel_cntl` with `regs/shift/mask` pointers.
- Dependencies/integration: Extends generic `panel_cntl.h` plus `dce/dce_panel_cntl.h`; consumed by `dcn301_panel_cntl.c`.
- Risks/study notes: The header exposes both power-sequencer and PWM-related fields; any register rename must be mirrored across macro lists and struct layouts.
