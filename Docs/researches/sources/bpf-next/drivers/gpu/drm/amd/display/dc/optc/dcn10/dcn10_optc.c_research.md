# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn10/dcn10_optc.c

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn10/dcn10_optc.c`
- Purpose: baseline DCN1.0 timing-generator/OTG implementation covering timing programming, blanking, clock enable, stereo, DRR, manual triggers, reset sync, CRC, test patterns, and hardware state readback.
- Important symbols: foundational helpers `apply_front_porch_workaround`, `optc1_program_timing`, `optc1_set_vtg_params`, `optc1_enable_crtc`, `optc1_disable_crtc`, `optc1_set_blank`, `optc1_enable_optc_clock`, `optc1_set_drr`, `optc1_set_test_pattern`, `optc1_configure_crc`, `optc1_get_crc`, `optc1_read_otg_state`, `optc1_is_two_pixels_per_container`; vtable `dcn10_tg_funcs`; init `dcn10_timing_generator_init`.
- Dependencies: `reg_helper.h`, `dc.h`, `dc_trace.h`, timing/CRC/stereo/test-pattern enums from the display core, plus the `optc` base object and function table.
- Integration role: this is the main reusable implementation later generations inherit from; newer OPTCs mostly swap specific funcs in the vtable and reuse the rest.
- Risks: validation explicitly rejects interlace even though several programming paths still handle interlace fields, which is a deliberate support gap. Timing math and sync polarity are register-spec sensitive. Test-pattern and stereo code are stateful enough that a bad call order can misprogram frame behavior.
- Study notes: this file is the behavioral center of the OPTC family. When later generations differ, start by diffing their vtables against `dcn10_tg_funcs`.
