# Research: sources/bpf-next/tools/arch/x86/include/uapi/asm/svm.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/uapi/asm/svm.h`
- UAPI constants for AMD SVM exits and SEV-ES/VMGEXIT software exit reasons. It also provides `SVM_EXIT_REASONS` as a macro mapping many numeric exits to printable names.
- Integration role is virtualization tooling and trace/diagnostic code that needs stable exit numbers. Risk: this file visibly depends on vector constants like `DE_VECTOR`/`GP_VECTOR` being available from surrounding x86 headers, so include order/context matters. These numeric codes are hardware/ABI contracts.
