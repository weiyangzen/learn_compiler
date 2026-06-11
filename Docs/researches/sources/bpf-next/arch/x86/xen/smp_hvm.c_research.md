# Research: sources/bpf-next/arch/x86/xen/smp_hvm.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/smp_hvm.c`
Purpose: installs Xen HVM-specific `smp_ops` and boot-CPU/secondary-CPU preparation rules.
Key pieces: `xen_hvm_smp_prepare_boot_cpu()` sets up `vcpu_info`, time ops, and PV spinlocks; `xen_hvm_smp_prepare_cpus()` initializes vector-callback IRQs and default invalid `xen_vcpu_id`; `xen_hvm_smp_init()` conditionally wires Xen send-IPI hooks.
Integration/risk/study: depends on `xen_have_vector_callback`; without it, Xen falls back to more native behavior and disables pvspin optimizations, so interrupt delivery model is the main study point.
