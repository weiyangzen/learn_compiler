# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu10_driver_if.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu10_driver_if.h`
- Purpose: SMU10 driver interface table layouts for watermarks, custom DPM tuning, and clock tables.
- Important symbols: `SMU10_DRIVER_IF_VERSION`, `FloatInIntFormat_t`, `DSPCLK_e`, `WatermarkRowGeneric_t`, `Watermarks_t`, `CustomDpmSettings_t`, `DpmClock_t`, and `DpmClocks_t`.
- Dependencies: standalone C type definitions; intended to be shared across driver/firmware boundary.
- Integration role: defines packed logical table content transferred via SMU table APIs, especially watermark programming and custom DPM coefficients.
- Risks: fixed-size level counts (`NUM_*_LEVELS`) are ABI commitments; changing them breaks table size/layout. `FloatInIntFormat_t` encodes fixed-point values explicitly, so callers must honor `numFractionalBits`.
