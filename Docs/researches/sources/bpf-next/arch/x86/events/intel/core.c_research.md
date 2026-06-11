# Research: sources/bpf-next/arch/x86/events/intel/core.c

Source group: `group-000908-91715c960e41`
Grouped report: `Docs/researches/groups/group-000908-91715c960e41_research.md`

## `sources/bpf-next/arch/x86/events/intel/core.c`

Purpose: primary Intel x86 PMU backend for `perf` on Core-family CPUs and later. It combines static model-specific event metadata with runtime PMU control: event encoding, constraint solving, PEBS/LBR/BTS handling, topdown metrics, guest/host MSR switching, IRQ/NMI overflow processing, sysfs format/event exposure, and CPU-model initialization.

Important symbols/configuration:
- Architectural event map: `intel_perfmon_event_map[]`, exposed through `intel_pmu_event_map()`.
- Model constraint tables: many `intel_*_event_constraints[]` arrays define which counters may host which events, including fixed counters, topdown slots/metrics, exclusivity, and hybrid-only restrictions.
- Extra MSR programming: `intel_*_extra_regs[]`, `intel_alt_er()`, `intel_fixup_er()`, shared-register accounting via `__intel_shared_reg_get_constraints()` / `__intel_shared_reg_put_constraints()`.
- Cache-event tables: `*_hw_cache_event_ids` and `*_hw_cache_extra_regs` translate generic `PERF_TYPE_HW_CACHE` requests into raw event encodings plus offcore-response masks.
- PMU lifecycle/control: `intel_pmu_disable_all()`, `intel_pmu_enable_all()`, `intel_pmu_enable_event()`, `intel_pmu_disable_event()`, `intel_pmu_read_event()`, `intel_pmu_set_period()`, `intel_pmu_update()`.
- Overflow/NMI path: `intel_pmu_handle_irq()`, `handle_pmi_common()`, `intel_pmu_save_and_restart()`, with PEBS/LBR/BTS/topdown special cases.
- Topdown metrics: `icl_*topdown*()` helpers, metric/fixed-counter coupling, reset/save/restore logic around `MSR_PERF_METRICS` and fixed counter 3.
- Hybrid PMU support: `intel_pmu_init_hybrid()`, `find_hybrid_pmu_for_cpu()`, `init_hybrid_pmu()`, per-type attribute visibility and per-PMU capability masks.
- Model init switch: `intel_pmu_init()` is the central dispatcher selecting event tables, quirks, extra regs, attributes, PEBS aliasing, and callbacks by CPU model.
- Sysfs/user ABI: `PMU_FORMAT_ATTR(...)`, event attribute strings (`EVENT_ATTR_STR*`), `attr_update[]` / `hybrid_attr_update[]`, visibility gates like `td_is_visible()`, `acr_is_visible()`, `hybrid_*_is_visible()`.

Dependencies and integration role:
- Depends heavily on generic x86 perf infrastructure from `../perf_event.h` and global `x86_pmu`; many helpers/macros are defined elsewhere (`static_call`, `hybrid()`, PEBS/LBR/BTS helpers, constraint macros, PMU structs).
- Talks directly to PMU MSRs with `rdmsrq()/wrmsrq()`, CPUID leaves `0xA` and perfmon-ext leaf `0x23`, APIC PMI delivery, debug store, Intel PT, and KVM guest PMU state.
- Acts as the model-specific glue between generic perf event scheduling and actual Intel hardware behavior/capabilities.

Risks / sharp edges visible here:
- Extremely table-driven and model-fragmented: adding or modifying support requires consistent updates across constraints, extra regs, cache tables, sysfs attrs, and init paths.
- NMI/PMI code is concurrency-sensitive; ordering around disable/ack/drain/re-enable is deliberate and easy to break.
- Shared extra-register allocation and HT exclusivity logic mutate scheduling constraints dynamically; fake-CPU validation paths and real scheduling paths differ intentionally.
- Topdown metrics are special: slots and metric counters must be kept synchronized, sometimes reset, sometimes preserved across context switch or PEBS drain.
- Hybrid support mixes global `x86_pmu` state with per-hybrid-PMU state; mistakes here can leak wrong capabilities/attrs across core types.
- Multiple errata workarounds are encoded in control flow (`nhm`, HT bug, TSX force abort, PEBS isolation, microcode checks); removing “odd” logic may reintroduce hardware bugs.
- `intel_pmu_init()` is a very large switch with side effects on globals and static calls; regression risk is high when touching common paths.

Study notes:
- Best reading order: `intel_pmu_init()` -> event enable/disable/read/update paths -> `intel_pmu_handle_irq()` -> constraint resolution (`intel_get_event_constraints()` family) -> PEBS/topdown/hybrid helpers.
- Distinguish three recurring concerns:
  1. event encoding metadata (`*_event_constraints`, `*_extra_regs`, cache tables),
  2. runtime programming/scheduling,
  3. model/quirk initialization.
- Watch how “fixed”, “metric”, “PEBS counter group”, “ACR group”, “branch counter logging”, and “hybrid big/small/tiny” each carve separate scheduling/control paths.
- The sysfs event strings and format attrs are part of the observable perf ABI for userspace tooling.
