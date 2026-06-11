# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/bus.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/bus.json`
This file defines A64FX-specific interconnect and memory-domain bus transactions, centered on CMG, Tofu, PCI, and local memory traffic. Important symbols are custom `BUS_READ_TOTAL_*` and `BUS_WRITE_TOTAL_*` events with codes `0x314`–`0x31E`, each explicitly scoped to “measured CMG” paths. It integrates as topology-aware traffic accounting for A64FX’s fabric, and the main risk is that the counters are directional and CMG-relative, so totals depend on which CMG is being measured.
