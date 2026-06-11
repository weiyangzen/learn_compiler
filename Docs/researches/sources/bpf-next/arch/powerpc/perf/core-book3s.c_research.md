# Research: sources/bpf-next/arch/powerpc/perf/core-book3s.c

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/core-book3s.c`
Purpose: main PowerPC Book3S perf PMU implementation. It owns event scheduling, MMCR/PMC programming, interrupt handling, BHRB support, EBB support, limited-counter workarounds, sysfs registration, and PMU-family dispatch/registration.

Important symbols/configuration: `struct cpu_hw_events` is the central per-CPU state bundle; `ppmu` is the active backend descriptor; `freeze_events_kernel` picks `MMCR0_FCS` vs `MMCR0_FCHV`; helper layers include PMC read/write, constraint solving (`power_check_constraints()`), exclude consistency (`check_excludes()`), limited-counter freeze/thaw logic, EBB helpers (`is_ebb_event()`, `ebb_switch_*()`), BHRB helpers (`power_pmu_bhrb_*()`), and PMAO workaround handling. Core perf hooks are `power_pmu_event_init/add/del/start/stop/read`, transaction hooks, and PMI path `perf_event_interrupt()` / `record_and_restart()`.

Dependencies/integration: depends on a `struct power_pmu` backend supplied by family-specific init code, MMCR/MMCRA/SIER/SIAR/SDAR SPRs, perf core transaction/group APIs, task/thread saved PMU state, BHRB assembly helper, and many PPC64-only feature flags. It registers the `"cpu"` PMU and selects a backend via `init_ppc64_pmu()` or explicit `register_power_pmu()`.

Risks: this is highly stateful code with many arch- and CPU-feature-dependent branches; limited-PMC behavior, EBB context switching, BHRB leakage avoidance, and PMI pending/overflow edge cases are all delicate; constraint solving backtracks across alternative event codes and group masks, so backend correctness is critical; some fields in `pt_regs` are intentionally overloaded during PMI handling.

Study notes: treat this file as three layers: generic perf lifecycle, PMU scheduling/programming, and sampling/interrupt plumbing. The backend `power_pmu` contract is essential for understanding how family-specific files plug in.
