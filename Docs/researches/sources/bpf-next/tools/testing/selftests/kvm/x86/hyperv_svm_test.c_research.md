# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_svm_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_svm_test.c`
SVM analogue of the eVMCS test, covering Hyper-V nested enlightenments on AMD: enlightened MSR bitmap behavior and direct nested TLB flush/synthetic vmexit behavior. `guest_code()` configures Hyper-V MSRs and VMCB enlightenments, runs L2, mutates the SVM MSR bitmap and clean bits, and validates exit codes such as `SVM_EXIT_MSR`, `SVM_EXIT_VMMCALL`, and `HV_SVM_EXITCODE_ENL`. Depends on `svm_util.h`, Hyper-V assist pages, nested direct flush support, and SVM intercept/clean-bit semantics. Study note: compare with `hyperv_evmcs.c` to see vendor-specific nested enlightenment plumbing.
