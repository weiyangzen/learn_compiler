# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/amd_fam14h_idle.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/amd_fam14h_idle.c`
Implements an AMD family 12h/14h package-idle monitor using PCI config counters. Key states are `!PC0`, `PC1`, `PC6`, and `NBP1`; lifecycle is `amd_fam14h_register` -> `start`/`stop` -> `unregister`. Dependencies include libpci, CPU vendor/family detection, common monitor interfaces, and timing helpers. Integration role is one plugin among the `cpupower monitor` backends registered via `idle_monitors.def`. Risks: hard-coded PCI slot/function assumptions are family-specific, counts are 32-bit and overflow after the documented window, and NBP1 is a boolean-style special case rather than a residency counter.
