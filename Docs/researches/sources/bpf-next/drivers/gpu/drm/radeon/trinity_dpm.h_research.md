# Research: sources/bpf-next/drivers/gpu/drm/radeon/trinity_dpm.h

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/trinity_dpm.h`
- Purpose: private data model and SMU-facing declarations for Trinity DPM.
- Important symbols/configuration: `struct trinity_pl` models one programmed power level; `struct trinity_ps` augments `radeon_ps` with NB P-state policy and UVD divider data; `struct trinity_sys_info` caches BIOS-derived clocks/voltages/UVD tables; `struct trinity_power_info` is the driver-private runtime state.
- Dependencies/integration: extends `sumo_dpm.h` types/macros and declares the public interface implemented in `trinity_smc.c` for SMU messages and mutex control.
- Risks: many feature toggles are plain booleans with no encapsulation; `TRINITY_POWERSTATE_FLAGS_*` reuse bit `0` across different flag namespaces, so callers must keep `nbps_flags` and `bapm_flags` separate.
- Study notes: this header is the schema for understanding `trinity_dpm.c`; follow `current_rps/current_ps` and `requested_rps/requested_ps` copying to see how generic DRM power-state objects are paired with Trinity-private payloads.
