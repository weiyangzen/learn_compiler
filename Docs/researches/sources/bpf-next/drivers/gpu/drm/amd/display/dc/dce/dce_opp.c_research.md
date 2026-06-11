# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_opp.c

Source group: `group-001391-3c7e0459a6bb`
Grouped report: `Docs/researches/groups/group-001391-3c7e0459a6bb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_opp.c`
- Purpose: output pixel processor / formatter programming for truncation, dithering, clamping, pixel encoding, dynamic expansion, and YCbCr420 formatter memory setup.
- Important symbols: `set_truncation`, `set_spatial_dither`, `set_temporal_dither`, `dce110_opp_set_clamping`, `set_pixel_encoding`, `program_formatter_420_memory`, `dce110_opp_program_fmt`, plus DCE6-specific reduced-feature variants.
- Dependencies/integration: depends on `dce_opp.h`, `reg_helper.h`, `dm_services.h`, and conversion helpers; exports an `opp_funcs` table that plugs into generic `output_pixel_processor`.
- Visible behavior: programs formatter state in a fixed order, with YCbCr420 requiring FMT memory source/power setup and a resync FIFO phase-lock clear/wait sequence. Dynamic expansion is only enabled for HDMI/DP signals and certain color depths.
- Risks: a number of capability paths are mask-guarded, so partially populated mask tables change behavior materially. DCE6 programmable clamp mode enables programmable clamping but, per comment, does not program component limit registers. Several large enums/constants at file top are unused in the provided code.
- Study notes: the code resets each reduction mode before enabling it, which makes the intended register baseline easy to follow when tracing output corruption.
