# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.h

Source group: `group-001444-c2c816c6fc65`
Grouped report: `Docs/researches/groups/group-001444-c2c816c6fc65_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.h`
- Purpose: DCN3.5 public header plus the register-list macro extensions needed by `dcn35_resource.c`.
- Important symbols/config: `DCN3_5_VMIN_DISPCLK_HZ`, `TO_DCN35_RES_POOL`, external DML descriptors `dcn3_5_ip` / `dcn3_5_soc`, `dcn35_patch_unknown_plane_state()`, `dcn35_create_resource_pool()`, and macro families such as `OPP_REG_LIST_DCN35_RI`, `SE_DCN35_REG_LIST_RI`, `LE_DCN35_REG_LIST_RI`, `MCIF_WB_COMMON_REG_LIST_DCN3_5_RI`, `HWSEQ_DCN35_REG_LIST`, and `OPTC_COMMON_REG_LIST_DCN3_5_RI`.
- Dependencies: includes `core_types.h` and assumes the register-construction environment from the `.c` file (`REG_STRUCT`, `BASE`, `SRI_*`, `SRII`, etc.). Many macros extend or reuse DCN20/DCN30/DCN32 lists.
- Integration role: this header is the hardware register schema source for DCN3.5 constructors and the small public API surface for the resource-pool variant.
- Risks: macro reuse across generations is dense and drift-prone. Some “DCN35” lists are thin wrappers over earlier-generation lists, so block-specific differences may be split between headers and constructors. Duplicate stream-encoder entries remain present here too, which makes auditing register coverage harder.
- Study notes: the most useful reading path is to map each macro family to the corresponding constructor in `dcn35_resource.c`; the header itself is mostly declarative scaffolding.
