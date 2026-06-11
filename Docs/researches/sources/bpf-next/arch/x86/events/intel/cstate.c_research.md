# Research: sources/bpf-next/arch/x86/events/intel/cstate.c

Source group: `group-000909-6f3651e6c7bb`
Grouped report: `Docs/researches/groups/group-000909-6f3651e6c7bb_research.md`

## `sources/bpf-next/arch/x86/events/intel/cstate.c`

- Purpose: exposes Intel C-state residency MSR counters as perf PMUs. It registers up to three read-only PMUs by scope: `cstate_core`, `cstate_pkg`, and `cstate_module`.
- Important symbols: `struct cstate_model` drives per-CPU-family feature masks and quirks; `core_msr[]`, `pkg_msr[]`, `module_msr[]` map perf config IDs to MSRs/sysfs groups; `cstate_pmu_event_init()` validates system-wide counting only, rejects sampling, and selects the MSR; `cstate_probe()` applies model quirks and probes MSR availability.
- Configuration/sysfs: event selectors are fixed `config` values (`event=0x00` etc.) published through PMU event groups; the shared format is `config:0-63`; PMU scopes are `CORE`, `PKG`/`DIE`, and `CLUSTER`.
- Dependencies: Linux perf PMU core, `perf_msr_probe()`, x86 CPU model matching via `x86_match_cpu()`, Intel MSR definitions, topology helpers like `topology_max_dies_per_package()`.
- Integration role: this is a perf-side adapter for free-running hardware residency counters already shared with tools like `turbostat`; init path is `module_init(cstate_pmu_init)` -> CPU match -> probe masks -> register only the supported scoped PMUs.
- Risks: visible quirk handling looks suspicious for KNL, because `KNL_CORE_C6_MSR` writes `pkg_msr[PERF_CSTATE_CORE_C6_RES].msr` instead of `core_msr[...]`; counter access is raw `rdmsrq()` with no sampling/interrupt path, so behavior is tightly tied to correct MSR tables; package scope is conditionally renamed to `cstate_die`, which matters for userspace expectations.
- Study notes: the long comment block is effectively the ABI map between perf event IDs and Intel residency MSRs; most of the file is static capability description plus lightweight perf glue.
