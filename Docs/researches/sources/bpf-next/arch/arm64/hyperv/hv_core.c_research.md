# Research: sources/bpf-next/arch/arm64/hyperv/hv_core.c

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/hyperv/hv_core.c`
- Purpose: Low-level ARM64 Hyper-V invocation layer: generic hypercalls, fast hypercalls, VP register access, and panic reporting.
- Important symbols: `hv_do_hypercall`, `hv_do_fast_hypercall8`, `hv_do_fast_hypercall16`, `hv_set_vpreg`, `hv_get_vpreg_128`, `hv_get_vpreg`, `hyperv_report_panic`. Dependencies include SMCCC HVC interfaces, `virt_to_phys`, Hyper-V register constants, and `BUG_ON`. Risks/study notes: `hv_set_vpreg`/`hv_get_vpreg_128` treat failures as fatal hypervisor breakage; `hyperv_report_panic` uses a static non-atomic guard and relies on higher-level panic serialization.
