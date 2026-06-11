# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn301/dcn301_optc.c

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn301/dcn301_optc.c`
- Purpose: DCN3.01 OPTC specialization that mainly overrides DRR handling and manual-trigger setup while otherwise reusing the DCN3.0 function mix.
- Important symbols: `optc301_set_drr`, `optc301_setup_manual_trigger`, local vtable `dcn30_tg_funcs`, `dcn301_timing_generator_init`.
- Dependencies: layered directly on DCN10/DCN20/DCN30 helpers such as `optc3_program_blank_color`, `optc3_set_odm_combine`, `optc2_program_manual_trigger`.
- Integration role: narrows DRR behavior for this ASIC; unlike DCN30’s inherited `optc1_set_drr`, it explicitly disables selectors and zeros min/max when DRR params are absent.
- Risks: behavior differs materially from DCN30 when DRR is disabled, so callers cannot assume all “DCN30-class” OPTCs treat empty DRR params the same. The local static vtable name `dcn30_tg_funcs` is reused here, which is harmless in C scope but easy to confuse in review.
- Study notes: this file is a good example of AMD overriding one policy-heavy function while keeping nearly the whole prior-generation vtable intact.
