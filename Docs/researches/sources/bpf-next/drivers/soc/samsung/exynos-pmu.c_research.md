# Research: sources/bpf-next/drivers/soc/samsung/exynos-pmu.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/samsung/exynos-pmu.c`
Purpose: Common Exynos PMU driver providing PMU regmap access, SoC-specific system-powerdown programming, and GS101-specific CPU hotplug/idle workarounds.

Important symbols/configuration: Global `pmu_base_addr` and `pmu_context` back helper APIs `pmu_raw_readl()/writel()` and `exynos_sys_powerdown_conf()`, which emits register tables and callbacks from `struct exynos_pmu_data`. Probe selects either a secure custom regmap (`tensor_sec_*`) or syscon regmap, optionally sets up GS101 CPU PM interactions with `google,pmu-intr-gen-syscon`, and populates child devices. GS101-specific paths use raw-spinlock-protected state, CPU PM notifier, CPUHP callbacks, and reboot/suspend flags to coordinate ACPM/firmware hints in `CPU_INFORM` and interrupt-generator registers.

Dependencies/integration: PMU match data from SoC-specific files, syscon/regmap, MFD, CPU hotplug and CPU PM frameworks, optional secure monitor hooks.

Risks/study notes: The GS101 paths are concurrency-heavy and deliberately use raw spinlocks because CPU PM notifiers can run with IRQs disabled. `exynos_get_pmu_regmap_by_phandle()` uses driver lookup to detect whether probe finished and returns `-EPROBE_DEFER` otherwise. Child population failure is only logged.
