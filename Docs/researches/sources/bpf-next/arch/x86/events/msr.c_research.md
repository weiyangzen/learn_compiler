# Research: sources/bpf-next/arch/x86/events/msr.c

Source group: `group-000911-ba9544f95d96`
Grouped report: `Docs/researches/groups/group-000911-ba9544f95d96_research.md`

## `sources/bpf-next/arch/x86/events/msr.c`
- Purpose: implements the simple `msr` perf PMU that exposes a small fixed set of MSR-backed counters/readouts such as TSC, APERF/MPERF, PPERF, SMI count, PTSC, IRPERF, and thermal margin.
- Important symbols/configuration: `enum perf_msr_id` defines the user-visible event IDs; `msr[]` maps each ID to an MSR number, sysfs event group, and availability probe. `msr_mask` is the runtime feature bitmap returned by `perf_msr_probe()`. `msr_event_init()` validates type, rejects sampling, bounds-checks `config`, applies `array_index_nospec()`, and binds `event_base`. `msr_event_update()` contains the interesting semantics: normal counters accumulate deltas, `MSR_SMI_COUNT` is sign-extended from 32 bits, and `MSR_IA32_THERM_STATUS` is exposed as an instantaneous temperature margin snapshot rather than a running counter.
- Dependencies: uses perf core PMU registration, sysfs attribute helpers, x86 feature detection (`boot_cpu_has`, `boot_cpu_data.x86_vendor`), MSR/TSC read helpers, and `perf_msr_probe()` from the local `probe.h` support path.
- Integration role: registers a global PMU named `msr` at init time via `perf_pmu_register(&pmu_msr, "msr", -1)`. The PMU is read-only/polling style: `PERF_PMU_CAP_NO_INTERRUPT` and `PERF_PMU_CAP_NO_EXCLUDE` advertise no sampling interrupts and no exclude-mode support.
- Risks: the API surface is intentionally narrow, but semantics are uneven across events. Thermal status is not cumulative and can return `-1` when invalid; SMI count handling assumes 32-bit signed rollover behavior; unsupported events depend on both CPU feature bits and `perf_msr_probe()` success. Users expecting sampling or privilege filters will get `-EINVAL`.
- Study notes: this file is small enough to read top-down. Focus on how sysfs exposure (`PMU_EVENT_ATTR_STRING`, `attr_groups`, `attr_update`) lines up with `enum perf_msr_id`, then trace the minimal perf lifecycle (`event_init` -> `start` -> `read/update` -> `stop/del`). The `no_check` TSC entry is the one exception to MSR-backed reads: it uses `rdtsc_ordered()` instead of `rdmsrq()`.
