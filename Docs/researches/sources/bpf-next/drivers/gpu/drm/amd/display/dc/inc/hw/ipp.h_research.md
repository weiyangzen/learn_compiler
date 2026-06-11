# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/ipp.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/ipp.h`
- Purpose: abstract interface for the Input Pixel Processor block.
- Important symbols: `input_pixel_processor`, `ipp_funcs`, prescale enums/params, overlay color-space enum, and callbacks for cursor programming, setup/bypass, prescale, LUT load, and degamma programming.
- Dependencies/integration: builds on `hw_shared.h` and `dc_hw_types.h`; consumes shared PWL/gamma types and DC cursor/color structs.
- Risks/study notes: this is pure vtable-style API, so behavior depends entirely on per-ASIC implementations; `MAXTRIX_*` names are typoed but part of the visible interface; callers must match `ipp_setup`/`ipp_program_*` sequencing to hardware expectations.
