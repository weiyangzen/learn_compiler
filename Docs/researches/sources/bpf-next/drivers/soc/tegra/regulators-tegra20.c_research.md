# Research: sources/bpf-next/drivers/soc/tegra/regulators-tegra20.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/regulators-tegra20.c`
Purpose: regulator coupler for Tegra20 that enforces cross-rail constraints among CORE, CPU, and RTC supplies.

Important symbols/configuration:
- `struct tegra_regulator_coupler` tracks attached regulators plus reboot/suspend mode flags and boot-derived minimum voltages.
- `tegra20_core_limit()` pins CORE minimum until PMC core-domain state is synced or reboot mode ends.
- `tegra20_core_rtc_update()` enforces visible constraints: CORE/RTC within `max_spread`, CPU at least ~120-125 mV below them, and suspend/reboot nominal adjustments.
- `tegra20_cpu_voltage_update()` sequences CPU and CORE/RTC changes safely depending on whether CPU voltage is rising or falling.
- Notifier hooks prepare safe voltages for suspend and soft reboot.

Dependencies:
- Regulator core coupler API, PM/reboot notifiers, `tegra_pmc_core_domain_state_synced()`, and fuse-derived `tegra_sku_info` for nominal voltage selection.

Integration role:
- Compensates for missing full runtime CORE DVFS integration by holding conservative minimum voltages until system PM state is trustworthy.
- Meant to attach automatically to DT-marked regulators on Tegra20 only.

Risks:
- Relies on DT annotations `nvidia,tegra-core-regulator`, `nvidia,tegra-rtc-regulator`, `nvidia,tegra-cpu-regulator`.
- Logs constraint violations but often continues trying to recover.
- Uses cached boot voltages as safety floors; if bootloader setup is poor, Linux inherits that policy.
- RTC voltage changes are forbidden directly; only CPU/CORE trigger balancing.

Study notes:
- This is policy code, not a regulator driver: it reacts to voltage changes elsewhere.
- The coupling behavior assumes `PM_SUSPEND_ON` balancing semantics.
