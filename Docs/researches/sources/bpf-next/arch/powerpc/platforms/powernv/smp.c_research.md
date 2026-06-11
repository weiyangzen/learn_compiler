# Research: sources/bpf-next/arch/powerpc/platforms/powernv/smp.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/smp.c`
Purpose: PowerNV SMP operations table and CPU hotplug/offline mechanics, including OPAL CPU start, interrupt-controller-specific CPU setup, doorbell/NMI IPI routing, and offline wake/restart handling. Key symbols are `pnv_smp_ops`, `pnv_smp_kick_cpu()`, `pnv_cpu_offline_self()`, `pnv_cause_nmi_ipi()`, and `pnv_smp_init()`.

Dependencies/integration: depends on OPAL CPU state queries, XIVE/XICS backends, PACA state, KVM host IPI state, and hotplug/kdump paths. Risks center on very stateful offline loops, architecture-specific wake reason decoding via `SRR1`, and subtle interactions between firmware-owned CPUs, kexec, and interrupt teardown.
