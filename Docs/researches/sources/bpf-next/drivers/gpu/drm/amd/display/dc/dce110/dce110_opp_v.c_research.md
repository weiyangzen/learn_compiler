# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_v.c

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_v.c`
- Purpose: minimal constructor for a DCE11 underlay OPP object.
- Important symbols: static `funcs` vtable with `opp_set_dyn_expansion`, `opp_destroy`, `opp_program_fmt`, `opp_program_bit_depth_reduction`; `dce110_opp_v_construct`.
- Dependencies: `dce/dce_opp.h`, `dce110_opp_v.h`, DCE11 register headers, generic `dm_services.h`.
- Integration role: binds base `opp_funcs` for underlay OPP instances; most behavior is inherited from generic DCE OPP helpers referenced in the vtable.
- Risks: file itself contains no specialized underlay logic beyond construction, so feature coverage depends on external generic implementations not shown here.
- Study notes: CSC/regamma hooks are not attached here; those are attached through transform callbacks instead.
