# Research: sources/bpf-next/drivers/soc/tegra/regulators-tegra30.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/regulators-tegra30.c`
Purpose: regulator coupler for Tegra30 enforcing CPU/CORE voltage relationships.

Important symbols/configuration:
- Similar `struct tegra_regulator_coupler` design, but only CORE and CPU rails are managed.
- `tegra30_core_limit()` delays deep CORE scaling until PMC core-domain state is synced.
- `tegra30_core_cpu_limit()` encodes minimum CORE voltage as a function of CPU voltage and some speedo IDs.
- `tegra30_voltage_update()` is the main balancing routine; it respects DT `max_spread` and `max_uV_step`, consumer constraints, reboot/suspend targets, and safe sequencing.
- Nominal voltage helpers use `tegra_sku_info.cpu_speedo_id` / `soc_speedo_id`.

Dependencies:
- Regulator coupler API, PM/reboot notifiers, PMC core-domain sync state, fuse speedo data.

Integration role:
- Provides safety rails for Tegra30 DVFS interactions before all CORE consumers are runtime-PM/OPP-synchronized.

Risks:
- Falls back to hardcoded defaults if DT omits `max_spread` or `max_uV_step`.
- Unknown or extreme voltage combinations return `-EINVAL`.
- Like the Tegra20 coupler, it assumes bootloader-provided voltages are initially sane enough to use as stored minima.

Study notes:
- The central logic is the iterative `cpu_target_uV` / `core_target_uV` stepping loop.
- Compared with Tegra20, the policy is simpler because there is no RTC rail coupling.
