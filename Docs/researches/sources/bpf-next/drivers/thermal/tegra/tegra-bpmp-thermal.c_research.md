# Research: sources/bpf-next/drivers/thermal/tegra/tegra-bpmp-thermal.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/tegra/tegra-bpmp-thermal.c`
- Purpose: Tegra thermal sensor driver that proxies temperature and trip programming to BPMP firmware via `MRQ_THERMAL`, then exposes each discovered sensor as a Linux thermal zone.
- Important symbols: `tegra_bpmp_thermal_zone`, `tegra_bpmp_thermal`, `__tegra_bpmp_thermal_get_temp()`, `tegra_bpmp_thermal_set_trips()`, `bpmp_mrq_thermal()`, `tegra_bpmp_thermal_probe()`.
- Dependencies: Linux thermal core/workqueues/platform bus plus Tegra BPMP ABI types from `<soc/tegra/bpmp.h>` and `<soc/tegra/bpmp-abi.h>`. DT match is `"nvidia,tegra186-bpmp-thermal"`.
- Integration role: probe asks firmware whether `CMD_THERMAL_SET_TRIP` is supported, discovers max zones, registers only readable zones with `devm_thermal_of_zone_register()`, then installs an MRQ handler so BPMP “trip reached” notifications become `thermal_zone_device_update(..., THERMAL_TRIP_VIOLATED)`.
- Risks: firmware return codes are collapsed to generic `-EINVAL` except `-BPMP_EFAULT -> -EAGAIN`; unreadable zones are silently skipped; work items scheduled from BPMP notifications are not explicitly flushed on remove, relying on devm/lifetime ordering.
- Study notes: this file is the clearest example here of interruptless thermal integration where firmware owns the hardware and Linux mainly translates ABI messages into thermal core callbacks.
