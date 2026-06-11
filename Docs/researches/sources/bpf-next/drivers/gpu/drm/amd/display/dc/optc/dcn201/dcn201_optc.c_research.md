# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn201/dcn201_optc.c

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn201/dcn201_optc.c`
- Purpose: DCN2.01 timing-generator specialization that mostly reuses DCN2.0/DCN1.0 behavior but narrows source selection and slightly changes timing validation/triplebuffer helpers.
- Important symbols: `optc201_triplebuffer_lock`, `optc201_triplebuffer_unlock`, `optc201_validate_timing`, `optc201_get_optc_source`, vtable `dcn201_tg_funcs`, `dcn201_timing_generator_init`.
- Dependencies: pulls behavior from `dcn10_optc` and `dcn20_optc`, especially `optc2_enable_crtc`, `optc2_configure_crc`, `optc2_setup_manual_trigger`.
- Integration role: ASIC-specific fork for a DCN2.x variant with single-source OPTC expectations and a slightly different policy surface.
- Risks: unlike DCN10 validation, this variant does not explicitly reject interlace, so support policy differs by ASIC. `get_optc_source` hardcodes one source and only reads `OPTC_SEG0_SRC_SEL`, so callers must not expect general ODM introspection here.
- Study notes: the generation-specific value is mostly in the vtable composition, not in large new algorithms.
