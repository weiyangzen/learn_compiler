# Research: sources/bpf-next/drivers/perf/arm_pmu_acpi.c

Source group: `group-002969-bba9da7bb979`
Grouped report: `Docs/researches/groups/group-002969-bba9da7bb979_research.md`

## `sources/bpf-next/drivers/perf/arm_pmu_acpi.c`
- Purpose: ACPI-side discovery and association of ARM PMUs and related devices (SPE/TRBE), including PMU IRQ parsing from MADT GICC entries and PMU-to-CPU binding by MIDR/heterogeneity ID.
- Important symbols/config: per-CPU `probed_pmus` and `pmu_irqs`; `arm_pmu_acpi_register_irq()` maps MADT `performance_interrupt` via `acpi_register_gsi()`; `arm_acpi_register_pmu_device()` registers synthetic SPE/TRBE platform devices only for homogeneous systems; `arm_pmu_acpi_probe()` performs IRQ setup, hotplug hook install, PMU allocation/init/registration.
- Dependencies/integration: relies on generic core helpers `armpmu_alloc()`, `armpmu_request_irq()`, `armpmu_register()`, and hotplug state `CPUHP_AP_PERF_ARM_ACPI_STARTING`; reads CPU identity from `read_cpuid_id()` / `cpu_data.reg_midr`; optional blocks depend on `CONFIG_ARM_SPE_PMU` and `CONFIG_CORESIGHT_TRBE`.
- Risks/study notes: ACPI path explicitly rejects heterogeneous PMU interrupt layouts and warns on mismatched PPIs; probe flow leaks conceptual complexity because PMU registration is front-loaded to currently online CPUs only; `init_fn(pmu) == -ENODEV` skips without freeing the just-allocated PMU in this visible code, worth checking elsewhere before assuming cleanup.
