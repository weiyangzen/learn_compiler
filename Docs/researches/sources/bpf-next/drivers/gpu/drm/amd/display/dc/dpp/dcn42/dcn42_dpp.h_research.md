# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn42/dcn42_dpp.h

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn42/dcn42_dpp.h`
- Purpose: DCN4.2 register/field extensions for histogram hardware on top of the DCN401 DPP model.
- Important symbols: `TO_DCN42_DPP`, `DPP_REG_LIST_SH_MASK_DCN42_COMMON`, `DPP_REG_FIELD_LIST_DCN42`, `DPP_REG_VARIABLE_LIST_DCN42`, `struct dcn42_dpp_registers`, `struct dcn42_dpp`.
- Dependencies: includes `dcn401_dpp.h` and reuses its field list before appending histogram-related fields.
- Integration role: exposes the additional histogram registers required by `dcn42_dpp.c` and keeps the DCN401 scaler/cursor register surface.
- Risks: macro blocks contain obvious duplicates such as repeated `CM_HIST_DATA` and `GAMCOR_MEM_PWR_DIS`; the header is highly repetitive and easy to desynchronize from hardware specs.
- Study notes: DCN42 keeps the DCN401 object shape but swaps in its own register/shift/mask structs to cover histogram support and split alpha LUT registers.
