# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega12/smu9_driver_if.h

Source group: `group-001594-04e97ddb1075`
Grouped report: `Docs/researches/groups/group-001594-04e97ddb1075_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/vega12/smu9_driver_if.h`
Purpose: Vega12-specific evolution of the SMU9 driver interface, with larger clock tables, feature masks, richer PP table content, metrics, overdrive, and activity-monitor coefficients.

Important symbols/configuration:
- `SMU9_DRIVER_IF_VERSION 0x10` and `PPTABLE_V12_SMU_VERSION 1` signal a newer ABI than the generic SMU9 header.
- Feature bits/masks (`FEATURE_*`) split SMU capabilities into a 32-bit control plane.
- `PPTable_t` is substantially richer: `FeaturesToRun[2]`, `DpmDescriptor[PPCLK_COUNT]`, per-clock frequency tables, Tdpm/fan/AVFS/telemetry/spread-spectrum/VR mapping fields, and many reserved paddings.
- Additional runtime-facing tables: `DriverSmuConfig_t`, `OverDriveTable_t`, `SmuMetrics_t`, `Watermarks_t`, `AvfsDebugTable_t`, `AvfsFuseOverride_t`, `DpmActivityMonitorCoeffInt_t`.
- Table IDs expand to include metrics, driver config, activity monitor coefficients, and overdrive.

Dependencies:
- Standalone except for standard integer types supplied by includers.
- Uses packed structs extensively.

Integration role:
- This is the host<->firmware binary contract for Vega12 SMU operations: boot configuration, metrics collection, overdrive programming, and activity-tuning data exchange.

Risks:
- Array sizes differ materially from older SMU9 (`NUM_GFXCLK_DPM_LEVELS 16`, separate VCLK/DCLK/ECLK/disp/pix/phy tables), so mixing headers across ASICs would corrupt layouts.
- Multiple reserved/padding regions imply firmware consumes exact offsets, not just named fields.
- `FeaturesToRun[2]` plus 32 feature bits suggests a partially future-proofed interface; code must know which word each feature lives in.

Study notes:
- This header supersedes rather than lightly extends the generic SMU9 contract.
- `SmuMetrics_t` is the most direct runtime status structure; `PPTable_t` is the configuration structure.
