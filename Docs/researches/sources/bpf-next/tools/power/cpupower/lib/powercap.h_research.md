# Research: sources/bpf-next/tools/power/cpupower/lib/powercap.h

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/powercap.h`
Declares the cpupower-side interface to Linux powercap/RAPL sysfs. `struct powercap_zone` models a zone tree under `/sys/devices/virtual/powercap`, with bounded child count/depth and feature bits for `power_uw` / `energy_uj`. Key APIs split into tree discovery (`powercap_init_zones`, `powercap_walk_zones`), global state (`powercap_get_enabled`, `powercap_set_enabled`, `powercap_get_driver`), and per-zone reads/writes. Integration role is as the ABI contract consumed by `powercap-info.c` and the RAPL idle monitor. Risks: fixed-size path/name buffers and hard-coded topology limits may truncate or miss newer zone layouts.
