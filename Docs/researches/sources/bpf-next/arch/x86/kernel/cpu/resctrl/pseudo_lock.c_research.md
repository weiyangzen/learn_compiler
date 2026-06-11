# Research: sources/bpf-next/arch/x86/kernel/cpu/resctrl/pseudo_lock.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/pseudo_lock.c`
- Purpose: pseudo-locking support layered on CAT, plus latency/residency measurement helpers.
- Important symbols: `resctrl_arch_get_prefetch_disable_bits()`, `resctrl_arch_pseudo_lock_fn()`, `resctrl_arch_measure_cycles_lat_fn()`, `measure_residency_fn()`, `resctrl_arch_measure_l2_residency()`, `resctrl_arch_measure_l3_residency()`.
- Dependencies/integration: manipulates `PQR_ASSOC`, `MSR_MISC_FEATURE_CONTROL`, raw perf counters, and tracepoints from `pseudo_lock_trace.h`; platform support is explicitly whitelisted by model.
- Risks/study notes: critical pseudo-lock loop disables interrupts and prefetchers and uses inline asm to minimize cache pollution; KASAN forces a less pure code path; residency measurement is model-specific and relies on raw event encodings.
