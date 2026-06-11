# Research: sources/bpf-next/arch/powerpc/perf/hv-common.c

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/hv-common.c`
- Purpose: shared helper to query hypervisor PMU capability bits via `H_GET_PERF_COUNTER_INFO`.
- Important symbols/config: `hv_perf_caps_get()` builds a packed request/response buffer containing `hv_get_perf_counter_info_params` and `hv_gpci_system_performance_capabilities`.
- Dependencies: depends on `hv-gpci.h` request definitions/macros, `hv-common.h` capability struct, and `plpar_hcall_norets()`.
- Integration role: central capability probe used by both `hv-24x7` and `hv-gpci` init and event validation paths.
- Risks: assumes returned structure layout matches the generated `hv-gpci` definitions; failure is passed through as raw hcall status.
- Study notes: capability decoding only exposes a small normalized subset: version, privileged collection, `ga`, `expanded`, `lab`.
