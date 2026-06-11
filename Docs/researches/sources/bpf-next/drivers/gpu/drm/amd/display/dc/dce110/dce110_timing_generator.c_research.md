# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator.c

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator.c`
- Purpose: primary DCE11 timing-generator implementation for normal display pipes, covering mode programming, blanking, DRR, synchronization, test patterns, blank control, and CRC.
- Important symbols: `dce110_timing_generator_program_timing_generator`, `dce110_timing_generator_program_blanking`, `dce110_timing_generator_validate_timing`, `dce110_timing_generator_set_drr`, GSL/reset-trigger helpers, CRC helpers, and `dce110_tg_funcs`.
- Dependencies: DCE11 CRTC/DCP register headers, BIOS hooks via `tg->bp->funcs`, DAL timing/color/test-pattern/CRC structs, `dce110_timing_generator.h`.
- Integration role: this is the main per-CRTC backend for DCE11; constructor fills a `timing_generator_funcs` vtable and stores register offsets for pipe-relative access.
- Risks: explicit rejection of interlace and all 3D in validation; several magic constants and hardware workarounds; many loops depend on live counters and can spin until hardware stalls are detected.
- Study notes: `use_vbios` selects full AtomBIOS timing programming vs direct blanking register writes; `is_two_pixels_per_container` only treats YCbCr420 specially in this generation.
