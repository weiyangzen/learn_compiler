# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/rapl_monitor.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/rapl_monitor.c`
Implements a powercap/RAPL monitor plugin that exposes energy deltas as monitor counters. It discovers zones via `powercap_init_zones`/`powercap_walk_zones`, records only zones advertising `energy_uj`, and returns delta microjoules through `rapl_get_count_uj`. Dependencies are the powercap library header/API and the shared monitor framework. Integration role is to let `cpupower monitor` display energy-domain counters alongside idle counters. Risks: current code prints zone names/return codes during registration, suggesting leftover debug output; there is no unregister/free path shown here; counter-wrap handling is only noted as TODO.
