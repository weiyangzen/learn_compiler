# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn10/dcn10_opp.h

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/opp/dcn10/dcn10_opp.h`
- Purpose: public interface and register-schema definition for the DCN1.0 OPP block.
- Important symbols: `TO_DCN10_OPP`, `OPP_REG_LIST_DCN10`, `OPP_COMMON_REG_VARIABLE_LIST`, `OPP_MASK_SH_LIST_DCN10`, `OPP_DCN10_REG_FIELD_LIST`; structs `dcn10_opp_registers`, `dcn10_opp_shift`, `dcn10_opp_mask`, `dcn10_opp`; function declarations matching the `.c` implementation.
- Dependencies: includes `opp.h` for the base `struct output_pixel_processor` and higher-level display parameter types.
- Integration role: provides the compile-time register metadata consumed by `REG_UPDATE`/`REG_GET` helpers and the runtime object layout used during OPP construction.
- Risks: this header is manually synchronized with register specs and later ASIC tables; field drift breaks programming without type errors. `is_write_to_ram_a_safe` exists in the struct but is not used in the visible DCN10 implementation, so other code likely relies on it.
- Study notes: the macro layers split cleanly into register addresses, field names, and C struct storage. That pattern repeats throughout AMD display IP blocks.
