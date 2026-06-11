# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn35/dcn35_dpp.h

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn35/dcn35_dpp.h`
- Purpose: DCN3.5 register-field extension header and public API declarations.
- Important symbols: `DPP_REG_LIST_SH_MASK_DCN35`, `DPP_REG_FIELD_LIST_DCN35`, `struct dcn35_dpp_shift`, `struct dcn35_dpp_mask`, `dpp35_construct`, `dpp35_dppclk_control`, `dpp35_set_fgcg`.
- Dependencies: builds on `dcn32_dpp.h` and thus on the full DCN3 register stack.
- Integration role: adds the extra shift/mask fields needed for FGCG and display-clock gate-disable programming while keeping the existing register-address struct.
- Risks: `DPP_FGCG_REP_DIS` is listed twice in the mask macro; the trailing include-guard comment is inconsistent.
- Study notes: unlike earlier headers, only shift/mask types are extended here; register addresses still come from `struct dcn3_dpp_registers`.
