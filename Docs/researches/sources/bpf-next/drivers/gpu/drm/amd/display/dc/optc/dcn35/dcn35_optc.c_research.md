# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn35/dcn35_optc.c

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn35/dcn35_optc.c`
- Purpose: DCN3.5 OPTC variant adding richer CRC support, long-vtotal handling, explicit OTG-disable wait, and fine-grain clock-gating control.
- Important symbols: `optc35_set_odm_combine()`, `optc35_get_crc()`, `optc35_configure_crc()`, `optc35_set_drr()`, `optc35_set_long_vtotal()`, `optc35_wait_otg_disable()`, `dcn35_timing_generator_set_fgcg()`, `dcn35_tg_funcs`.
- Dependencies: uses `dc_dmub_srv.h` for DMUB-triggered DRR flows and `dc->debug` flags for CRC double-buffering and fine-grain clock-gating.
- Integration role: becomes the first visible OPTC generation with windowed CRC engine configuration and long-vtotal support; later DCN4.2 reuses parts of this implementation.
- Risks/study notes: CRC path dynamically checks mask availability to decide between 16-bit and 32-bit registers; `optc35_setup_manual_trigger()` is named like the vtable callback but falls back to calling `optc->funcs->setup_manual_trigger`, so tracing call flow requires care; `optc35_wait_otg_disable()` waits on `OTG_CLOCK_CONTROL` with `OTG_CURRENT_MASTER_EN_STATE`, which looks inconsistent with other code that reads that field from `OTG_CONTROL`.
