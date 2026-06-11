# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/cursor_reg_cache.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/cursor_reg_cache.h`
- Defines cached register-layout mirrors for HUBP/DPP cursor programming.
- Important symbols are packed unions like `reg_cursor_control_cfg`, `reg_cur0_control_cfg`, and aggregate caches `cursor_position_cache_hubp`, `cursor_attribute_cache_hubp`, `cursor_position_cache_dpp`, `cursor_attribute_cache_dpp`, plus `cursor_rect` and `cursor_attributes_cfg`.
- Integration/risk notes: embedded in `hubp` and `dpp` runtime structs to cache programmed cursor state. Risks are bitfield layout/compiler assumptions and hardcoded field widths that must match register definitions exactly.
