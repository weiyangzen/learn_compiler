# Research: sources/bpf-next/arch/x86/kernel/apic/x2apic_cluster.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

## `sources/bpf-next/arch/x86/kernel/apic/x2apic_cluster.c`
- Purpose: x2APIC logical-cluster driver that collapses IPI broadcasts per cluster and maintains logical APIC IDs plus per-cluster CPU masks.
- Important symbols:
  `x86_cpu_to_logical_apicid`, per-CPU `ipi_mask`, per-CPU `cluster_masks`;
  `x2apic_send_IPI_mask*()` coalesces one IPI per cluster;
  `alloc_clustermask()`, `prefill_clustermask()`, `x2apic_prepare_cpu()`, `x2apic_dead_cpu()` manage cluster state through CPUHP.
- Dependencies: x2APIC MSR write path, CPU hotplug state machine, per-CPU APIC IDs, cpumasks.
- Integration role: alternative x2APIC backend for systems using logical cluster destinations instead of physical x2APIC routing.
- Risks/study notes: correctness depends on consistent cluster-mask sharing across present/possible CPUs; allocation is split between boot-time assumptions and post-boot hotplug repair paths.
