# Research: sources/bpf-next/arch/powerpc/kvm/trace_hv.h

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/kvm/trace_hv.h`
Book3S HV tracepoints for guest entry/exit, page faults, hypercalls, vcore scheduling, vcpu run, and optional pseries nested counters. Large symbolic tables map hcalls, KVM resume reasons, and hypervisor return codes; the active events include `kvm_guest_enter`, `kvm_guest_exit`, `kvm_page_fault_*`, `kvm_hcall_*`, `kvmppc_run_core`, `kvmppc_vcore_*`, `kvmppc_run_vcpu_*`, and `kvmppc_vcpu_stats`. Integration is deep in HV fast paths, so trace fields should be treated as observability ABI and any added dereference cost matters.
