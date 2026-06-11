# Research: sources/bpf-next/drivers/gpu/drm/radeon/ci_dpm.h

Source group: `group-001774-3f22a5218c63`
Grouped report: `Docs/researches/groups/group-001774-3f22a5218c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/ci_dpm.h`
- Purpose: internal header defining CI-family DPM state, table formats, constants, flags, and the SMC helper API boundary used by `ci_dpm.c` and `ci_smc.c`.
- Important symbols/configuration:
  - Core software power-state types: `struct ci_pl`, `struct ci_ps`, `struct ci_dpm_level`, `struct ci_single_dpm_table`, `struct ci_dpm_table`.
  - Memory-controller support structures: `struct ci_mc_reg_entry`, `struct ci_mc_reg_table`.
  - Leakage / ULV / boot-state bookkeeping: `struct ci_ulv_parm`, `struct ci_leakage_voltage`, `struct ci_vbios_boot_state`.
  - Large per-device private state: `struct ci_power_info`, which aggregates parsed tables, SMC offsets/tables, feature caps, runtime flags, thermal/fan state, and cached current/requested PS copies.
  - Powertune/DIDT config metadata: `enum ci_pt_config_reg_type`, `struct ci_pt_config_reg`, `struct ci_pt_defaults`.
  - Update flags and feature bits: `DPMTABLE_*`, `POWERCONTAINMENT_FEATURE_*`, voltage-control mode defines.
  - Tuning defaults/constants: `CISLAND_TARGETACTIVITY_DFLT`, `CISLAND_MCLK_TARGETACTIVITY_DFLT`, `CISLAND_MINIMUM_ENGINE_CLOCK`, PCIe performance request constants.
- Dependencies:
  - Pulls in `ppsmc.h`, `radeon.h`, and `smu7_discrete.h`; many members are direct `SMU7_Discrete_*` table types.
  - Exposes prototypes for low-level SMC SRAM and clock/reset helpers implemented in `ci_smc.c`.
- Integration role:
  - Serves as the shared contract between the high-level DPM policy code and the SMC access layer.
  - `struct ci_power_info` is the central anchor stored in `rdev->pm.dpm.priv`; nearly every runtime path in `ci_dpm.c` reads or mutates it.
- Risks / sharp edges visible in definitions:
  - `struct ci_power_info` is very broad and mixes persistent capability flags, parsed firmware data, transient runtime state, and binary upload buffers; this increases coupling and makes partial initialization/error unwinding fragile.
  - Many fields depend on table-count conventions inherited from firmware (`SMU7_MAX_LEVELS_*`, `MAX_AC_TIMING_ENTRIES`, `SMU7_DISCRETE_MC_REGISTER_ARRAY_SIZE`); misuse can silently truncate or reject states.
  - Boolean capability flags are numerous and interdependent; correctness depends on call sites setting them consistently before feature enable.
- Study notes:
  - Start with `struct ci_power_info`; it explains most of what `ci_dpm.c` is trying to build and manage.
  - The header is also the quickest map of which subsystems exist in this implementation: voltage control, PCIe, ULV, CAC/powertune, MC timing, thermal/fan, and SMC table upload.
