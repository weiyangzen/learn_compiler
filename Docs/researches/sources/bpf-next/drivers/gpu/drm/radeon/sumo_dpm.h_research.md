# Research: sources/bpf-next/drivers/gpu/drm/radeon/sumo_dpm.h

Source group: `group-001798-459c34d4996e`
Grouped report: `Docs/researches/groups/group-001798-459c34d4996e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/sumo_dpm.h`
- Purpose: internal Sumo DPM data model, defaults, and cross-file prototypes.
- Important symbols: `struct sumo_pl`, `struct sumo_ps`, `struct sumo_sys_info`, `struct sumo_power_info`; policy flags `SUMO_POWERSTATE_FLAGS_FORCE_NBPS1_STATE` and `SUMO_POWERSTATE_FLAGS_BOOST_STATE`; default tuning constants like `SUMO_GICST_DFLT`, `SUMO_SST_DFLT`, `SUMO_GFXPOWERGATINGT_DFLT`.
- Dependencies: includes `atom.h` and `radeon.h`; exposes APIs implemented across `sumo_dpm.c` and `sumo_smc.c`.
- Integration role: shared contract between the Sumo DPM policy code and its SMU support code, carrying parsed BIOS data, runtime state, and feature toggles.
- Risks: small fixed arrays (`SUMO_MAX_HARDWARE_POWERLEVELS`, `SUMO_MAX_NUMBER_VOLTAGES`) mean parser assumptions are tight; mutable booleans in `sumo_power_info` gate major hardware behavior and must be initialized coherently.
- Study notes: read this first when studying `sumo_dpm.c`; it explains what a “power state” means for this platform and where persistent runtime state lives.
