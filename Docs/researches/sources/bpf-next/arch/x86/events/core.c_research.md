# Research: sources/bpf-next/arch/x86/events/core.c

Source group: `group-000907-9eb5afb9dc6d`
Grouped report: `Docs/researches/groups/group-000907-9eb5afb9dc6d_research.md`

## `sources/bpf-next/arch/x86/events/core.c`
- Purpose: central x86 perf PMU core. It initializes the vendor PMU backend, reserves PMC hardware, validates/schedules events, manages PMU enable/disable and PMI handling, exposes sysfs metadata, handles RDPMC user access, and provides x86-specific callchain/misc-flag/userpage support.
- Important symbols:
  - Global state: `struct x86_pmu x86_pmu`, base `struct pmu pmu`, per-CPU `cpu_hw_events`, `active_events`, `pmc_refcount`.
  - Static-call indirection: many `DEFINE_STATIC_CALL_*` sites bind generic core operations to vendor-specific implementations after init.
  - `x86_perf_event_update()` / `x86_perf_event_set_period()`: common raw-count delta and sampling-period machinery.
  - `x86_pmu_event_init()`, `x86_pmu_add()/del()/start()/stop()`, `x86_schedule_events()`: main event validation and scheduling flow.
  - `perf_event_nmi_handler()` / `x86_pmu_handle_irq()`: shared PMI entry path and generic overflow handling.
  - `init_hw_perf_events()`: vendor detection, sanity checks, sysfs group setup, NMI/CPU-hotplug registration, PMU registration.
- Configuration/interface:
  - Sysfs groups: `events`, `format`, `caps`, plus writable `rdpmc`.
  - Supports generic hardware events, hw-cache events, precise-IP constraints, AUX output matching, transactional group scheduling, and hybrid PMUs.
  - `rdpmc` modes `0/1/2` alter global and per-event user-space counter readability.
- Dependencies/integration:
  - Sits between generic perf core and vendor backends (`intel_pmu_init()`, `amd_pmu_init()`, `zhaoxin_pmu_init()`).
  - Integrates with APIC/NMI, KVM guest PMU mediation, PEBS/LBR/BTS/ds buffers, CPU hotplug, hybrid PMU support, and unwind/callchain code.
- Risks/quirks:
  - Hardware reservation and exclusivity are reference-counted across the whole system; incorrect destroy paths leak global PMC ownership.
  - Scheduling is constraint-based with backtracking and special handling for paired counters, metrics counters, HT workarounds, and hybrid PMUs.
  - Group validation uses a fake `cpu_hw_events` context; extra-reg or hybrid mismatches are caught there, not lazily later.
  - `rdpmc` accessibility depends on both global mode and event flags; changes are intentionally not retroactive to active events.
- Study notes:
  - Best reading order: init (`init_hw_perf_events`) -> event init (`x86_pmu_event_init`) -> scheduling (`collect_events`, `x86_schedule_events`) -> runtime (`enable`, `start`, PMI handler).
  - This file defines many perf ABI-visible behaviors even when the actual counting backend lives in vendor code.
