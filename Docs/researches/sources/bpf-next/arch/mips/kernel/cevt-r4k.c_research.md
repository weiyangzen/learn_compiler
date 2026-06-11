# Research: sources/bpf-next/arch/mips/kernel/cevt-r4k.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/cevt-r4k.c`
- Purpose: CP0 Count/Compare-based per-CPU oneshot clockevent support for generic MIPS.
- Important symbols: `mips_next_event`, `calculate_min_delta`, `c0_compare_interrupt`, `c0_compare_int_usable`, `get_c0_compare_int`, cpufreq notifier, `r4k_clockevent_init`.
- Dependencies/integration: couples CP0 counter/compare semantics, perf counter sharing, per-CPU clockevent devices, IRQ routing hook, and cpufreq updates.
- Risks/study notes: virtualization and shared perf IRQs are explicit complexity drivers; `calculate_min_delta` exists to avoid too-small deltas under emulation/hypervisor latency.
