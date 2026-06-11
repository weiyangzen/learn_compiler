# Research: sources/bpf-next/drivers/acpi/processor_thermal.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/processor_thermal.c`
- Purpose: exposes each processor as a thermal cooling device, combining cpufreq reduction steps and ACPI throttling states into one cooling-state space.
- Important symbols/configuration: `cpufreq_thermal_max_step`, `cpufreq_thermal_reduction_pctg`, per-package `cpufreq_thermal_reduction_step`; callbacks are `processor_get_max_state()`, `processor_get_cur_state()`, `processor_set_cur_state()`.
- Dependencies: thermal cooling framework, cpufreq QoS, processor throttling support, topology helpers, and ACPI processor objects.
- Integration role: links ACPI processor thermal policy to generic Linux thermal governors through `thermal_cooling_device_register()`.
- Risks: “per package” state is emulated via `phys_package_first_cpu()` and explicitly loses state across some hot-unplug scenarios; cooling steps depend on cpufreq policy presence and silently degrade when cpufreq is absent.
- Study notes: cooling levels first consume cpufreq reduction states, then spill into ACPI T-states; sysfs links are created in both directions between processor device and cooling device.
