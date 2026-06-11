# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn35/dcn35_dpp.c

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn35/dcn35_dpp.c`
- Purpose: DCN3.5 specialization for DPP clock control, FCNV bias/scale programming, FGCG control, and ASIC-revision-specific gating behavior.
- Important symbols: `dpp35_dppclk_control`, `dpp35_program_bias_and_scale_fcnv`, `dcn35_dpp_funcs`, `dpp35_construct`, `dpp35_set_fgcg`.
- Dependencies: reuses `dpp32_construct` and most DCN3.x helper functions; accesses base state as `struct dcn20_dpp` for clock-control fields.
- Integration role: overrides the inherited vtable after DCN3.2 construction and adds DCN3.5-specific clock/power workarounds.
- Risks: deeply nested `if/else` structure in `dpp35_dppclk_control` is easy to misread; revision check `hw_internal_rev < 0x40` is magic-numbered; block-removal comments still mention DCN3.2.
- Study notes: `dpp35_construct` demonstrates the inheritance model used here: construct as DCN3.2 first, then swap function pointers and set generation quirks.
