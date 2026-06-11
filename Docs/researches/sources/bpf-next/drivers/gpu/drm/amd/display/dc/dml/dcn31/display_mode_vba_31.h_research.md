# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.h

Source group: `group-001406-111b5400b7ed`
Grouped report: `Docs/researches/groups/group-001406-111b5400b7ed_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.h`
- Purpose: thin DCN3.1 DML interface header exposing the main VBA recalculation entry points and one writeback clock helper.
- Important symbols: `dml31_recalculate()`, `dml31_ModeSupportAndSystemConfigurationFull()`, and `dml31_CalculateWriteBackDISPCLK(...)`. The last function takes source format, scaling ratios, taps, widths, timing totals, and line-buffer size, so it is part of the bandwidth/clock-model surface rather than register programming.
- Dependencies: requires `struct display_mode_lib` and `enum source_format_class` definitions from other DML headers; this file only declares, it does not define ownership or layout.
- Integration role: acts as a versioned API boundary for DCN31 mode-support / system-configuration logic, likely consumed by higher-level DC display planning code and by DCN31 register-calculation paths.
- Risks: ABI/API changes here ripple widely because the prototypes use many primitive arguments instead of parameter structs; argument ordering mistakes are easy, especially for the writeback calculator.
- Study notes: this header is useful as an entry-point map; actual behavior, units, and rounding rules live elsewhere.
