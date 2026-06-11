# Research: sources/bpf-next/arch/x86/include/uapi/asm/svm.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/svm.h`
Purpose: AMD SVM exit-code and VMGEXIT UAPI definitions plus reason დეკoding tables. Important symbols: `SVM_EXIT_*`, `SVM_VMGEXIT_*`, `SVM_EXIT_REASONS`, `SVM_VMGEXIT_TERM_REASON(...)`. Dependencies/integration: used by KVM tooling, tracing, and code that needs stable symbolic names for SVM exits, including SEV-ES/SNP guest requests. Risks/study notes: numeric values are architectural/ABI-facing; VMGEXIT space blends hardware and software-defined events.
