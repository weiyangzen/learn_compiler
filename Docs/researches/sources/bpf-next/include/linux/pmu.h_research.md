# Research: sources/bpf-next/include/linux/pmu.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pmu.h`
Legacy PowerMac PMU interface for battery, RTC, shutdown/restart, backlight, and ADB request handling. Important symbols are request helpers (`pmu_request`, `pmu_queue_request`, `pmu_wait_complete`), PM hooks (`pmu_suspend/resume`), battery globals (`pmu_batteries`, `pmu_power_flags`), and battery/model flag constants. It integrates architecture/platform code with a specific microcontroller; risks are global-state coupling, compile-time feature branching (`CONFIG_ADB_PMU`, `CONFIG_SUSPEND`, `CONFIG_PPC32`), and the age/platform specificity of the ABI.
