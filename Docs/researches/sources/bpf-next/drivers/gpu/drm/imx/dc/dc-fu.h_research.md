# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-fu.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-fu.h`
- Purpose: common fetch-unit type/ops/header definitions.
- Important symbols: register field macros, enums for fraction/input/raster/YUV modes, `struct dc_fu_ops`, `struct dc_fu`, helper declarations.
- Dependencies: regmap, DRM fourcc, `dc-pe.h`.
- Integration role: typed interface used by plane code and by the FetchLayer/FetchWarp component implementations.
- Risks: function-pointer table requires each specialization to fill mandatory ops like `set_fmt`/`set_framedimensions`; counts like `DC_FETCHUNIT_FRAC_NUM` shape register arrays everywhere.
- Study notes: `name[21]` and `link_id` are used for debug and inter-block routing.
