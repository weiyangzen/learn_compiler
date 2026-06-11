# Research: sources/bpf-next/arch/powerpc/kvm/trace.h

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/kvm/trace.h`
Common KVM PowerPC tracepoint definitions for instruction emulation, TLB writes/invalidations, and request checks. Visible events are `kvm_ppc_instr`, `kvm_stlb_inval`, `kvm_stlb_write`, `kvm_gtlb_write`, and `kvm_check_requests`, each defining the userspace-visible field layout. Integration is through ftrace/tracefs generated code from `trace/define_trace.h`; field names and `TP_printk` formats are effectively tooling ABI.
