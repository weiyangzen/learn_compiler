# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_panel_cntl.h

Source group: `group-001391-3c7e0459a6bb`
Grouped report: `Docs/researches/groups/group-001391-3c7e0459a6bb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_panel_cntl.h`
- Purpose: register definitions and object layout for DCE/DCN panel control blocks.
- Important symbols: `DCE_PANEL_CNTL_REG_LIST`, `DCN_PANEL_CNTL_REG_LIST`, `DCE_PANEL_CNTL_MASK_SH_LIST`, `DCE_PANEL_CNTL_REG_FIELD_LIST(type)`, and structs `dce_panel_cntl_registers`, `dce_panel_cntl_shift`, `dce_panel_cntl_mask`, `dce_panel_cntl`.
- Dependencies/integration: depends on `panel_cntl.h`; provides the register and field metadata consumed by `dce_panel_cntl.c`.
- Risks/study notes: the header supports both DCE-style absolute register naming and DCN `BASE(...) + mm...` addressing. That makes the same implementation usable across families, but also means wrong register-table selection would silently target the wrong MMIO space.
