# Research: sources/bpf-next/drivers/pps/Kconfig

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/Kconfig`
Purpose: top-level PPS feature gating. Important configuration: `PPS` builds `pps_core`, `PPS_DEBUG` adds debug logging, `NTP_PPS` enables in-kernel time consumer support but is blocked by `NO_HZ_COMMON`, and it includes client/generator submenus. Integration/risk/study notes: this file controls whether `kc.c` is compiled into the core and whether client/generator trees even appear; the tickless restriction is explicit and important for understanding why hardpps support is optional.
