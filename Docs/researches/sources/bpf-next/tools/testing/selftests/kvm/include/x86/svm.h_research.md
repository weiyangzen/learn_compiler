# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/svm.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/svm.h`
- Purpose: AMD SVM/VMCB ABI mirror and bitfield catalog: intercept enums, Hyper-V enlightened VMCB overlay, control/save-area structs, TLB/io/event injection masks, and SVM control bits.
- Dependencies/integration: consumed by SVM, SEV, and nested-virt tests, plus `svm_util.h`; it lets userspace selftests construct/manipulate VMCBs directly.
- Risks/study: packed layout fidelity is critical. The header is mostly structural ABI, so the main review task is keeping offsets/bit definitions synchronized with hardware/KVM expectations.
