# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/svm_util.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/svm_util.h`
- Purpose: higher-level SVM test helpers around `struct svm_test_data`, `vmmcall()`, STGI/CLGI wrappers, VMCB/NPT allocation/setup, guest entry, NPT enablement, and SEV device opening.
- Dependencies/integration: wraps `svm.h`, `processor.h`, and kernel `asm/svm.h`; tests use it to bootstrap nested-SVM guest environments without hand-allocating every control page.
- Risks/study: `vmmcall()` intentionally clobbers many GPRs and feeds “safe” values to avoid L0 hypercall handling; that behavior is deliberate and should shape how guest code is written around it.
