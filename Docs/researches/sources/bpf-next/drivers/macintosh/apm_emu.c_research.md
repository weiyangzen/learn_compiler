# Research: sources/bpf-next/drivers/macintosh/apm_emu.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/apm_emu.c`
Purpose: installs an APM emulation power-status provider backed by PMU battery state.

Important symbols/configuration: thresholds `APM_CRITICAL` and `APM_LOW`; `pmu_apm_get_power_status()` computes aggregate battery percent, time, charging state, and AC state from globals like `pmu_battery_count`, `pmu_batteries[]`, and `pmu_power_flags`.

Dependencies: `linux/apm-emulation.h`, ADB/PMU interfaces.

Integration role: module init assigns global hook `apm_get_power_status`; exit clears it if still owned by this module.

Risks: relies entirely on mutable PMU globals without locking here; percentage/time math mixes battery types and uses different formulas for smart vs non-smart batteries; negative amperage convention is assumed.

Study notes: if no batteries are present it forces `APM_AC_ONLINE`; `time_units` are minutes; charge percentage is averaged across present batteries, not capacity-weighted beyond per-pack normalization.
