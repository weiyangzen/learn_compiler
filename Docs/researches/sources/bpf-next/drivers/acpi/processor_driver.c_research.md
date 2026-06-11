# Research: sources/bpf-next/drivers/acpi/processor_driver.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/processor_driver.c`
- Purpose: top-level ACPI processor driver lifecycle, including driver registration, CPU hotplug callbacks, ACPI notify handling, cpufreq notifier hookup, and init/exit sequencing.
- Important symbols: `acpi_processor_notify()` handles performance/power/throttling/highest-perf events; `__acpi_processor_start()` wires CPPC, power, performance, thermal, and notify state; `acpi_soft_cpu_online()` / `acpi_soft_cpu_dead()` integrate with CPU hotplug.
- Dependencies: ACPI device core, `cpu_subsys`, cpufreq/cpuidle, thermal support, processor submodules via `internal.h`, and CPPC helpers.
- Integration role: this is the coordinator for the processor submodules; it registers the idle driver early, starts per-CPU ACPI state on online, and tears it down on remove.
- Risks: `cpuhp_setup_state_nocalls(CPUHP_ACPI_CPUDRV_DEAD, ...)` has no error handling in this file; behavior depends heavily on submodule init order, especially `acpi_processor_power_init()` before thermal registration and notify installation.
- Study notes: the driver intentionally remains loadable when ACPI is disabled so non-ACPI cpufreq drivers can still use exported symbols; soft-online logic distinguishes “first physical online” from normal online transitions via `previously_online`.
