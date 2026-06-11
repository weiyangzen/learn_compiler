# Research: sources/bpf-next/drivers/thermal/Kconfig

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/Kconfig`
- Purpose: top-level thermal subsystem configuration, covering framework core, governors, hwmon/OF support, test/debug features, and a large set of platform drivers.
- Important symbols/config: `THERMAL`, governor choice via `THERMAL_DEFAULT_GOV_*`, framework features like `THERMAL_NETLINK`, `THERMAL_HWMON`, `THERMAL_OF`, cooling integrations like `CPU_FREQ_THERMAL`, `CPU_IDLE_THERMAL`, `DEVFREQ_THERMAL`.
- Dependencies/integration: this file is the build-time feature matrix for the entire thermal tree, including submenus for vendor families and conditional inclusion of child `Kconfig` files.
- Risks/study notes: defaults matter a lot here, especially default governor and hwmon exposure; several options are security/operationally sensitive (`THERMAL_EMULATION`, debugfs/testing); driver behavior elsewhere often assumes corresponding framework options are enabled.
