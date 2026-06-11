# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu11_driver_if.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu11_driver_if.h`
- Purpose: large SMU11 driver/firmware ABI header covering PPTables, metrics, watermarks, AVFS data, overdrive, activity monitor coefficients, feature masks, and control enums.
- Important symbols: `PPTable_t` is the dominant ABI structure; other key types are `SmuMetrics_t`, `OverDriveTable_t`, `Watermarks_t`, `DriverSmuConfig_t`, `AvfsDebugTable_t`, `AvfsFuseOverride_t`, and `DpmActivityMonitorCoeffInt_t`.
- Configuration surface: defines clock-domain counts, feature bits/masks, DPM override bits, I2C controller schema, AVFS math structs, table IDs, workload bits, and telemetry/throttler status bit positions.
- Dependencies: self-contained type definitions, but tightly coupled to SMU11 firmware expectations and external transport code that reads/writes numbered tables.
- Integration role: this is the primary firmware ABI contract for SMU11-class devices. Driver code populates/transfers `PPTable_t`, reads `SmuMetrics_t`, programs watermarks/overdrive, and interprets throttling/feature status via these layouts.
- Risks: structure packing and field order are critical; many arrays are dimensioned by macros and cannot drift independently; mask definitions mix `1` and `1ULL`, showing width sensitivity; comments note versioning discipline, but the actual `SMU11_DRIVER_IF_VERSION` define is commented out here, so version coordination must happen elsewhere.
