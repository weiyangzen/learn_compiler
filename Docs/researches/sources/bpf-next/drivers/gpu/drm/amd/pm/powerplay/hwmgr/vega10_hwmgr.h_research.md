# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_hwmgr.h

Source group: `group-001588-dcbb47527aed`
Grouped report: `Docs/researches/groups/group-001588-dcbb47527aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_hwmgr.h`
- **Purpose:** Declares the Vega10 PM backend’s data model: feature indices, power-state structs, DPM tables, registry/config state, ODN tables, SMU table wrappers, and public entrypoints.
- **Important symbols/configuration:** `GNLD_*` enumerates SMU feature slots and defines `GNLD_DPM_MAX`/`GNLD_FEATURES_MAX`; `SMC_DPM_FEATURES` is the bitmap used to start/stop core DPM features. Key runtime structs are `vega10_power_state`, `vega10_single_dpm_table`, `vega10_dpm_table`, `vega10_registry_data`, `vega10_odn_dpm_table`, `vega10_smc_state_table`, and the top-level `vega10_hwmgr`.
- **Capacity/layout constraints:** `VEGA10_MAX_HARDWARE_POWERLEVELS`, `MAX_REGULAR_DPM_NUMBER`, `MAX_PCIE_CONF`, and `VEGA10_MAX_LEAKAGE_COUNT` set many static array sizes that the `.c` code relies on when trimming and filling tables.
- **Dependencies:** Pulls in `hwmgr.h`, `smu9_driver_if.h`, `ppatomctrl.h`, `ppatomfwctrl.h`, `vega10_ppsmc.h`, and `vega10_powertune.h`, so it sits at the intersection of generic powerplay, firmware control, and SMU table definitions.
- **Integration role:** Acts as the shared contract between `vega10_hwmgr.c` and related helpers/modules. The function prototypes expose only a few entrypoints externally; most of the value is in shared struct definitions.
- **Risks:** Feature enum order is effectively ABI for sysfs reporting and bitmask operations. Static array sizing means count validation in callers is essential; many code paths assume table counts fit `MAX_REGULAR_DPM_NUMBER`. The registry/config struct is large and sparse, so uninitialized or stale fields can subtly alter capability decisions.
- **Study notes:** This header explains most “magic numbers” and field accesses in `vega10_hwmgr.c`; it is the right place to decode state ownership and which tables are firmware-facing versus software-only.
