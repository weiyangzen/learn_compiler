# Research: sources/bpf-next/arch/mips/kernel/perf_event_mipsxx.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/perf_event_mipsxx.c`
Purpose: MIPS PMU driver backing `perf_event` for multiple CPU families (24K/34K/74K/proAptiv/P5600/I6x00/Loongson/Octeon/BMIPS5000), including counter allocation, event encoding, IRQ handling, and PMU registration.

Important symbols/configuration: `struct mips_pmu mipspmu`, per-CPU `cpu_hw_events`, `mips_perf_event`, `mipspmu_event_init/add/del/start/stop/read`, `mipsxx_pmu_map_raw_event`, many CPU-specific general/cache event maps, `init_hw_perf_events()` via `early_initcall`. Behavior is heavily gated by `CONFIG_MIPS_MT_SMP`, `CONFIG_MIPS_PERF_SHARED_TC_COUNTERS`, `CONFIG_CPU_BMIPS5000`, CPU type, and Loongson PMU subtype detection.

Dependencies/integration: Tied to CP0 perf counter/control accessors, Linux perf core (`struct pmu`, `perf_event_update_userpage`, overflow delivery), SMP/VPE topology helpers, timer-shared IRQ fallback via `perf_irq`, and platform IRQ definitions.

Risks: Raw-event handling uses global mutable `raw_event` guarded by `raw_event_mutex`; counter allocation is greedy and can fail for compatible-but-constrained mixed events; shared-TC counter locking/pausing is subtle; Loongson type-specific bit layouts and 48-bit counter special cases are easy regression points; IRQ sharing with timer path is delicate.

Study notes: Track the lifecycle `event_init -> __hw_perf_event_init -> add -> start -> IRQ overflow -> stop/del`. The core abstraction is `hwc->event_base` encoding range/counter mask/event id, then CPU-specific maps/raw decoders feed that encoding.
