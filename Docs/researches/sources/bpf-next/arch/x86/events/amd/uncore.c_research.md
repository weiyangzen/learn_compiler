# Research: sources/bpf-next/arch/x86/events/amd/uncore.c

Source group: `group-000907-9eb5afb9dc6d`
Grouped report: `Docs/researches/groups/group-000907-9eb5afb9dc6d_research.md`

## `sources/bpf-next/arch/x86/events/amd/uncore.c`
- Purpose: module PMUs for AMD/Hygon uncore blocks: Data Fabric/Northbridge, L2/L3, and PerfMonV2 UMC counters, with shared-context management across CPUs that see the same uncore instance.
- Important symbols:
  - `struct amd_uncore_ctx`: shared context for one physical uncore domain; holds bound CPU, event slots, active bitmap, and polling hrtimer.
  - `struct amd_uncore_pmu`: per-exported PMU instance with MSR base, counter count, RDPMC base, group id, active CPU mask, and per-CPU context pointers.
  - `union amd_uncore_info`: per-CPU discovery result carrying group/context identity, PMC count, and auxiliary mask data.
  - `amd_uncore_ctx_init()/move()/free()`: establish shared contexts among sibling CPUs, migrate perf contexts on hotplug, and manage refcounts.
  - `amd_uncore_read()/start()/stop()/add()/del()`: generic counter lifecycle; UMC overrides `start` and `read`.
- Configuration/interface:
  - Sysfs `format` varies by PMU type and family using mutable attribute arrays plus `attr_update`.
  - DF/NB raw event masks switch between legacy and PerfMonV2 formats; L3 adds slice/core/thread selectors; UMC exposes `rdwrmask`.
  - PMUs are system-wide only with `PERF_PMU_CAP_NO_INTERRUPT`.
- Dependencies/integration:
  - Depends on CPU topology helpers (`topology_logical_package_id`, `per_cpu_llc_id`, sibling sharing), CPUID leaf `0x80000022`, MSR layouts for DF/L3/UMC, CPU hotplug state machine, and perf core.
  - Uses hrtimer polling because overflow interrupts are not used.
- Risks/quirks:
  - Shared-context logic is central: events are remapped onto one representative CPU per uncore domain, and hotplug must migrate both context and `active_mask`.
  - Format attribute arrays are modified during one-time init; this is compact but stateful and easy to misread.
  - UMC counters saturate instead of wrapping; `amd_uncore_umc_read()` proactively resets on high-bit threshold to avoid losing counts.
  - DF RDPMC indices become discontiguous when more than four counters exist; `amd_uncore_df_add()` patches this after generic assignment.
- Study notes:
  - Read by PMU type: DF init, L3 init, UMC init each layer specializations atop the generic shared-context core.
  - Hotplug callbacks (`starting`, `online`, `down_prepare`, `dead`) are as important as event callbacks for understanding correctness.
