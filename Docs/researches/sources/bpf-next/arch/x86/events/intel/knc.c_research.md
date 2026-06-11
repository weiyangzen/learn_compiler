# Research: sources/bpf-next/arch/x86/events/intel/knc.c

Source group: `group-000909-6f3651e6c7bb`
Grouped report: `Docs/researches/groups/group-000909-6f3651e6c7bb_research.md`

## `sources/bpf-next/arch/x86/events/intel/knc.c`

- Purpose: Xeon Phi Knights Corner PMU driver. It defines generic/cache event mappings, event constraints, interrupt handling, and PMU operations for this non-architectural Intel PMU.
- Important symbols: `knc_perfmon_event_map[]`, `knc_hw_cache_event_ids[][][]`, `knc_event_constraints[]`, `knc_pmu_handle_irq()`, and the `knc_pmu` descriptor assigned into `x86_pmu` by `knc_pmu_init()`.
- Configuration: exposes standard raw perf format fields `event`, `umask`, `edge`, `inv`, `cmask`; uses KNC-specific global PMU MSRs `MSR_KNC_IA32_PERF_GLOBAL_STATUS`, `_OVF_CONTROL`, `_GLOBAL_CTRL`; only two counters are enabled through `KNC_ENABLE_COUNTER0/1`.
- Dependencies: generic x86 perf core via `../perf_event.h`, APIC IRQ accounting, low-level MSR helpers, and generic sched/event constraint helpers like `x86_schedule_events()` and `x86_get_event_constraints()`.
- Integration role: plugs KNC-specific PMU behavior into the common x86 perf framework, including overflow acknowledgment and user-visible event/cache tables.
- Risks: extremely limited hardware surface with `cntr_mask64 = 0x3`; IRQ handler loops until status clears and hard-stops after 100 iterations, indicating possible stuck-overflow scenarios; raw event usability depends on constraints rather than a large architectural event set.
- Study notes: compared with newer Intel PMUs, this file is compact and mostly declarative. The main architecture-specific behavior is the custom global control/status MSRs and the dedicated IRQ path.
