# Research: sources/bpf-next/drivers/thermal/intel/x86_pkg_temp_thermal.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/x86_pkg_temp_thermal.c`
Implements package-threshold thermal zones using `MSR_IA32_PACKAGE_THERM_INTERRUPT`, with one zone per logical die/package, delayed notification work, and CPU-hotplug-aware retargeting. Important symbols are `struct zone_device`, `pkg_temp_thermal_device_add()`, `pkg_thermal_notify()`, trip init via CPUID leaf 6, and the exported callback registration into `platform_thermal_package_notify`; dependencies include Intel TCC, MSRs, thermal core, debugfs, and CPU hotplug, with study focus on raw-spinlock plus mutex coordination during package CPU removal and deferred work rescheduling.
