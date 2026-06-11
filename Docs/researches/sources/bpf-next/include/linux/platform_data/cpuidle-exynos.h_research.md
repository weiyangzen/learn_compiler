# Research: sources/bpf-next/include/linux/platform_data/cpuidle-exynos.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/cpuidle-exynos.h`
Declares Exynos-specific cpuidle callbacks. `struct cpuidle_exynos_data` supplies AFTR entry/powerdown functions and optional pre/post hooks around AFTR. Integration role is SoC-specific idle sequencing, and the risk is implicit execution context: these hooks likely run in delicate low-power paths with strict ordering requirements not visible here.
