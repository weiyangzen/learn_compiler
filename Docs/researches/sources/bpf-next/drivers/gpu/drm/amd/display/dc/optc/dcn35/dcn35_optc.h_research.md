# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn35/dcn35_optc.h

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn35/dcn35_optc.h`
- Purpose: extends the DCN3.2 OPTC mask schema for DCN3.5 and DCN3.6-specific CRC capabilities.
- Important symbols: `OPTC_COMMON_MASK_SH_LIST_DCN3_5(mask_sh)`, `OPTC_COMMON_MASK_SH_LIST_DCN3_6(mask_sh)`, `dcn35_timing_generator_init()`, `dcn35_timing_generator_set_fgcg()`, `optc35_set_drr()`, `optc35_set_long_vtotal()`, `optc35_configure_crc()`.
- Dependencies: includes `dcn32/dcn32_optc.h` and layers new CRC window/readback/FGCG fields on top.
- Integration role: supplies the field coverage needed by `optc35_configure_crc()`, `optc35_get_crc()`, long-vtotal programming, and FGCG toggling.
- Risks/study notes: the split between `DCN3_5` and `DCN3_6` macros shows that the C code is written to tolerate optional register blocks; when debugging CRC behavior, confirm which mask set the build actually instantiates.
