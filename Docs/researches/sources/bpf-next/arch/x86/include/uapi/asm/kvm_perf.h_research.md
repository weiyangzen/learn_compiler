# Research: sources/bpf-next/arch/x86/include/uapi/asm/kvm_perf.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/kvm_perf.h`
Purpose: helper header for perf tooling around KVM x86 exits. Important symbols: includes `svm.h`, `vmx.h`, `kvm.h`; defines `DECODE_STR_LEN`, `VCPU_ID`, `KVM_ENTRY_TRACE`, `KVM_EXIT_TRACE`, `KVM_EXIT_REASON`. Dependencies/integration: intended for userspace perf decode scripts/tools correlating tracepoints with VMX/SVM exit reasons. Risks/study notes: mostly naming glue.
