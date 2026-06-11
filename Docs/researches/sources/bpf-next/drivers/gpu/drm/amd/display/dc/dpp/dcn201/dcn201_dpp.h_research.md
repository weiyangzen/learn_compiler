# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn201/dcn201_dpp.h

Source group: `group-001418-20494885642d`
Grouped report: `Docs/researches/groups/group-001418-20494885642d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn201/dcn201_dpp.h`
- Purpose: thin DCN201 header wrapper over DCN20 definitions. It aliases most register/field macros, defines DCN201-specific register/shift/mask structs, and declares `dpp201_construct`.
- Important symbols: `TF_REG_LIST_DCN201`, `TF_REG_LIST_SH_MASK_DCN201`, `TF_REG_FIELD_LIST_DCN201`, `dcn201_dpp_shift`, `dcn201_dpp_mask`, `dcn201_dpp_registers`, and `dcn201_dpp`.
- Dependencies: directly includes `dcn20/dcn20_dpp.h`, so DCN201 inherits the DCN2 field namespace and most function/type definitions.
- Integration role: provides the typed register container used by `dcn201_dpp.c`; unlike full DCN20 register structs, `dcn201_dpp_registers` only expands `DPP_DCN2_REG_VARIABLE_LIST` and omits the appended DCN20 B-bank CSC/gamut-remap register block.
- Study notes: the struct shape matches the implementation choice to use more DCN1-style CM programming paths in DCN201.
- Risks: because the macro aliases are broad but the register struct is narrower, code-path selection must stay consistent; any accidental use of DCN20-only appended registers from DCN201 code would be a structural mismatch.
