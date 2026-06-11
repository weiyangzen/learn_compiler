# Research: sources/bpf-next/arch/x86/kernel/acpi/cppc.c

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/cppc.c`
- Purpose: x86 CPPC backend, primarily for AMD/Hygon, implementing FFH register access, highest-performance queries, preferred-core detection, and scheduler frequency invariance setup.
- Important symbols/config: `cpc_supported_by_cpu()`, `cpc_read_ffh()`, `cpc_write_ffh()`, `amd_get_highest_perf()`, `amd_detect_prefcore()`, `amd_get_boost_ratio_numerator()`; constants `CPPC_HIGHEST_PERF_PERFORMANCE` and `CPPC_HIGHEST_PERF_PREFCORE`; cached state in `amd_pref_core_detected` and `boost_numerator`.
- Dependencies: ACPI CPPC layer (`cppc_get_perf_caps`, `cppc_get_highest_perf`), AMD MSRs (`MSR_AMD_CPPC_CAP1`), topology (`get_topology_cpu_type()`), scheduler invariance (`freq_invariance_set_perf_ratio()`), CPU feature checks.
- Integration role: bridges generic ACPI CPPC and AMD-specific performance semantics so amd-pstate/scheduler code can get stable boost and preferred-core data.
- Risks: vendor/model gating is table-driven and brittle; several paths use hardcoded performance numerators for specific Zen families; preferred-core detection is cached globally after sampling online CPUs, so behavior assumes homogeneous enough system state.
- Study notes: the key branch is “MSR-native CPPC vs ACPI CPPC fallback”; preferred-core support is inferred by observing differing `highest_perf` values across online CPUs, not by a dedicated explicit flag.
