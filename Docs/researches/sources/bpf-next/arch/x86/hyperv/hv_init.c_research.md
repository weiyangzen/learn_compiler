# Research: sources/bpf-next/arch/x86/hyperv/hv_init.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/hv_init.c`
- Purpose: main x86 Hyper-V initialization/cleanup path: hypercall page setup, VP assist pages, GHCB mapping, reenlightenment, clock/timer/APIC hooks, root crash support, and suspend/resume handling.
- Important symbols/config: global `hv_hypercall_pg`, `hv_set_hypercall_pg()`, `hv_cpu_init/die()`, reenlightenment callbacks/work, `hv_suspend/hv_resume`, `hyperv_init()`, `hyperv_cleanup()`, `hyperv_report_panic()`, `hv_is_hyperv_initialized()`, `hv_apicid_to_vp_index()`.
- Dependencies/integration: depends on `hv_common_*`, Hyper-V MSRs/hypercalls, syscore, CPU hotplug, TDX/SNP isolation helpers, PCI init hooks, timer/APIC init hooks, and root-partition logic.
- Risks/study notes: many code paths branch on root vs guest, paravisor presence, and isolation type. Hypercall page semantics differ for root partitions and TDX guests. Suspend tears down the hypercall page deliberately to avoid stale executable mappings.
