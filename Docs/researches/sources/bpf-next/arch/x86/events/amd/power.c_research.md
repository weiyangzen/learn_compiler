# Research: sources/bpf-next/arch/x86/events/amd/power.c

Source group: `group-000907-9eb5afb9dc6d`
Grouped report: `Docs/researches/groups/group-000907-9eb5afb9dc6d_research.md`

## `sources/bpf-next/arch/x86/events/amd/power.c`
- Purpose: module PMU for AMD accumulated processor power reporting, exporting package-level power as a perf counting event.
- Important symbols:
  - `event_update()`: reads `MSR_F15H_CU_PWR_ACCUMULATOR` and `MSR_F15H_PTSC`, computes delta power scaled into micro-watts, and accumulates into `event->count`.
  - `cpu_pwr_sample_ratio` and `max_cu_acc_power`: hardware-derived scaling/rollover parameters.
  - `cpu_mask`: one representative CPU per compute unit/package used for event placement and hotplug migration.
  - `power_cpu_init()/power_cpu_exit()`: maintain `cpu_mask` and migrate contexts when the representative CPU goes offline.
- Configuration/interface:
  - Only event supported is `power-pkg` (`event=0x01`), with unit metadata `mWatts` and scale `1e-3`.
  - PMU is system-wide only (`perf_invalid_context`, `PERF_PMU_CAP_NO_EXCLUDE`) and rejects sampling (`sample_period` must be zero).
- Dependencies/integration:
  - Uses family 15h MSRs, CPU feature probe `X86_FEATURE_ACC_POWER`, CPUID leaf `0x80000007`, CPU hotplug state, and generic perf PMU callbacks.
- Risks/quirks:
  - `event_update()` divides by PTSC delta with no explicit zero check; correctness depends on monotonically increasing PTSC.
  - Power is measured through representative CPUs per sibling mask, so CPU-hotplug migration is correctness-critical.
  - Only vendor/family `AMD 0x15` is accepted here.
- Study notes:
  - This PMU is simple: no interrupts, no extra registers, just read/scale/accumulate.
  - The sysfs event metadata is part of the user-visible perf ABI.
