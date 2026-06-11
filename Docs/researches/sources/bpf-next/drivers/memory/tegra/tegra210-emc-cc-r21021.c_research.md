# Research: sources/bpf-next/drivers/memory/tegra/tegra210-emc-cc-r21021.c

Source group: `group-002276-63dc7a39f964`
Grouped report: `Docs/researches/groups/group-002276-63dc7a39f964_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra210-emc-cc-r21021.c`
Purpose: Concrete Tegra210 EMC clock-change/training sequence implementation for table revision `0x7` (`DVFS_CLOCK_CHANGE_VERSION 21021`).

Important symbols/configuration:
- `tegra210_emc_r21021`: exported sequence object with `.set_clock` and `.periodic_compensation`.
- Periodic compensation path:
  - moving-average helpers/macros over `ptfv_list[]`
  - `tegra210_emc_get_clktree_delay()`
  - `periodic_compensation_handler()`
  - `tegra210_emc_r21021_periodic_compensation()`
- Main DVFS sequence:
  - `tegra210_emc_r21021_set_clock()`
  - extremely stateful, hardware-specific sequence covering DLL disable/prelock, autocal staging, LPDDR4/LPDDR3/DDR3-specific MRW/ZQCAL flows, shadow register programming, MC LA/updown programming, power ramp down/up, clock trigger, and post-change restore.
- Verbosity flags (`INFO`, `STEPS`, `REG_LISTS`, etc.) are compiled in but currently all route through `dev_dbg()` with no runtime flag gating.

Dependencies:
- `tegra210-emc.h` and `tegra210-mc.h` for register indexes, timing structure layout, helper prototypes, and DRAM-type constants.
- Shared helpers from `tegra210-emc-core.c`: `tegra210_emc_timing_update()`, `tegra210_emc_dll_disable()`, `tegra210_emc_do_clock_change()`, `tegra210_emc_compensate()`, `ccfifo_writel()`, etc.

Integration role:
- This is the hardware choreography engine used by the Tegra210 EMC core once a timing table revision matches `0x7`.
- It translates a timing-table entry into the precise register writes and waits required for safe DRAM frequency switching.

Risks:
- Very high complexity and heavy dependence on opaque timing-table fields; small mistakes can break DRAM stability.
- Many constants are “policy in code” rather than data-driven, especially LPDDR4 WAR/ZQCAL logic.
- Uses static local state `fsp_for_next_freq`, so sequence behavior depends on prior transitions.

Study notes:
- Treat this as microcode expressed in C.
- Best approach is to study it in phases: periodic compensation, prelock, shadow programming, clock trigger, and post-switch restore. Reading it together with the core helper file is necessary.
