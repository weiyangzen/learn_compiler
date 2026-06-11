# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn20/dcn20_optc.h

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn20/dcn20_optc.h`
- Purpose: DCN2.0 OPTC register and field extensions for ODM, DSC, GSL windows, keepout, DWB routing, DRR readback, and pipe update status.
- Important symbols: `TG_COMMON_REG_LIST_DCN2_0`, `TG_COMMON_MASK_SH_LIST_DCN2_0`; prototypes for `dcn20_timing_generator_init` and the `optc2_*` helpers.
- Dependencies: includes `dcn10/dcn10_optc.h` and extends its common schema.
- Integration role: supplies the extra register metadata needed by the DCN20 `.c` overrides, especially for ODM segment selection and DSC programming.
- Risks: the header assumes compatible underlying storage in the shared `dcn_optc_*` structs from the DCN10 header. Register aliasing between `OTG_GLOBAL_CONTROL*`, `OPTC_*`, and `DWB_SOURCE_SELECT` makes bad field selection easy.
- Study notes: use this header together with `dcn10_optc.h` to understand which fields became first-class in DCN2.0 instead of being absent or hardwired.
