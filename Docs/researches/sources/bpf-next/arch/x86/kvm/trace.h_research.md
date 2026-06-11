# Research: sources/bpf-next/arch/x86/kvm/trace.h

Source group: `group-000940-000111e57ea0`
Grouped report: `Docs/researches/groups/group-000940-000111e57ea0_research.md`

## `sources/bpf-next/arch/x86/kvm/trace.h`
- Purpose: central KVM tracepoint definition header, including many SVM-relevant events used by the files above.
- Important groups visible here: guest entry/exit (`kvm_entry`, `kvm_exit`, `kvm_nested_vmexit`), instruction/emulation tracing, page faults, MSR/CR/PIO/APIC activity, interrupt injection, nested SVM/VMX traces, AVIC traces, Hyper-V traces, and SEV/VMGEXIT/RMP fault traces.
- Integration role for this subset: `svm.c` emits several of these directly, e.g. `trace_kvm_entry`, `trace_kvm_exit`, `trace_kvm_page_fault`, `trace_kvm_fast_mmio`, `trace_kvm_invlpga`, `trace_kvm_skinit`, `trace_kvm_ple_window_update`, and APICv-related events. `CREATE_TRACE_POINTS` support also special-cases protected guests by masking RIP reads through `tracing_kvm_rip_read()`.
- Dependencies: Linux tracepoint infrastructure plus `asm/vmx.h`, `asm/svm.h`, pvclock/clocksource headers, and the `kvm_x86_ops` entry/exit info callbacks. This is not SVM-only, but it exposes the observability surface SVM code relies on.
- Visible risks/anomalies: tracepoints read live vCPU state in `TP_fast_assign`, so consistency depends on callers. There is also a visible assignment bug in `kvm_xen_hypercall`: `__entry->a4` is assigned twice and `a5` is never assigned, which would produce incorrect trace output.
- Study notes: when tracing SVM behavior, `TRACE_EVENT_KVM_EXIT`, `kvm_nested_vmenter`, `kvm_nested_vmexit_inject`, `kvm_inj_virq`, `kvm_page_fault`, `kvm_apicv_*`, and `kvm_vmgexit_*` are the most directly relevant definitions in this subset.
