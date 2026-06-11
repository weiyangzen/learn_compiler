# Research: sources/bpf-next/arch/x86/events/zhaoxin/core.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/events/zhaoxin/core.c`
- Purpose: Zhaoxin PMU backend implementing Architectural PerfMon v2-like support, event maps, cache-event tables, IRQ handling, and fixed/general counter enable/disable logic.
- Important symbols/config: `zx_pmon_event_map`, `zxc_event_constraints`, `zxd_event_constraints`, `zxd_hw_cache_event_ids`, `zxe_hw_cache_event_ids`, `zhaoxin_pmu` function table, `zhaoxin_pmu_handle_irq()`, `zhaoxin_pmu_init()`. Uses `X86_CONFIG(...)` for synthesized stalled-cycle events.
- Dependencies/integration: plugs into the generic x86 perf core via global `x86_pmu`, `hw_cache_event_ids`, constraint iteration macros, MSR addresses from `perf_event.h`, and APIC/NMI overflow handling.
- Risks/study notes: model/family matching is manual and mutates global event maps per family. ZXC has special status-ack requirements (`enabled_ack`) and reduced event availability. Counter constraints are widened at init time by OR’ing in general counter masks and adjusting weights, so reading post-init constraints matters more than static initializers.
