# Research: sources/bpf-next/include/soc/tegra/pm.h

Source group: `group-003848-5dae3e15f13d`
Grouped report: `Docs/researches/groups/group-003848-5dae3e15f13d_research.md`

## `sources/bpf-next/include/soc/tegra/pm.h`
This header defines Tegra suspend modes and low-level PM entry points for ARM Tegra systems. The central enum is `tegra_suspend_mode` with LP2/LP1/LP0 and sentinel values, and the key APIs are mode validation, the low-level `tegra_resume()` entry point, CPU LP2 helpers, and suspend initialization, all only real for `CONFIG_PM_SLEEP && CONFIG_ARM && CONFIG_ARCH_TEGRA`. It integrates with Tegra suspend/CPU-hotplug code and with PMC interfaces declared elsewhere. Risk/study note: the stubbed fallbacks return `TEGRA_SUSPEND_NONE` or `-ENOTSUPP`, so callers must handle unsupported PM paths cleanly.
