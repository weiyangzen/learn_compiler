# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce60/dce60_timing_generator.c

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce60/dce60_timing_generator.c`
- Purpose: DCE6 timing-generator implementation built largely by reusing DCE110 logic, with register-offset tables and a few generation-specific overrides.
- Important symbols: `reg_offsets`, `program_pix_dur`, `program_timing`, `dce60_timing_generator_enable_advanced_request`, `dce60_configure_crc`, and `dce60_tg_funcs`.
- Dependencies: DCE6 register headers, shared DCE110 timing-generator code/header, DAL timing types, logger interface.
- Integration role: compatibility layer that maps DCE6 hardware onto the newer timing-generator abstraction; constructor fills both direct and derived offsets.
- Risks: several functions simply inherit DCE110 behavior even though hardware differs; CRC support is effectively a no-op because DCE6 lacks `CRTC_CRC_CNTL`; `derived_offsets` are set, but visible code still mostly uses `offsets`.
- Study notes: if `use_vbios` is false, it programs pipe pixel duration before delegating to the shared timing-programming path; DCE6 advanced-request handling differs because `CRTC_PREFETCH_EN` lives in `CRTC_CONTROL`.
