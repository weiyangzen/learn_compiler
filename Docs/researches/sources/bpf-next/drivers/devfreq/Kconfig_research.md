# Research: sources/bpf-next/drivers/devfreq/Kconfig

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/devfreq/Kconfig`
- Kconfig menu for generic devfreq plus governors and several platform drivers.
- Important symbols/config: `PM_DEVFREQ`, governors (`SIMPLE_ONDEMAND`, `PERFORMANCE`, `POWERSAVE`, `USERSPACE`, `PASSIVE`), and platform drivers like Exynos, Hisilicon, i.MX, Tegra, etc.
- Integration role: this subset is configuration-only; it defines what generic DVFS framework pieces and SoC backends can be built, including the nested `drivers/devfreq/event/Kconfig`.
- Risks / study notes: platform entries often select governors/event drivers automatically. The help text clarifies the 1-device-to-1-devfreq-instance model and expected OPP notifier integration.
