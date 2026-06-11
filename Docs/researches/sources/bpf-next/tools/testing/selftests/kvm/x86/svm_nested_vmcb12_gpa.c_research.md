# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/svm_nested_vmcb12_gpa.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/svm_nested_vmcb12_gpa.c`
Purpose: validates bad `vmcb12` GPA handling for `VMRUN`, `VMLOAD`, `VMSAVE`, and nested VM-Exit paths. Important symbols: sync IDs `SYNC_GP` / `SYNC_L2_STARTED`, helper variants `l1_vmrun`, `l1_vmload`, `l1_vmsave`, `l1_vmexit`, `unmappable_gpa()`, and harness-generated one-vCPU subtests. Dependencies/integration: SVM helpers plus the selftest harness macros from `kvm_test_harness.h`; host mutates saved nested state directly for the VM-exit case. Risks/study notes: the file distinguishes invalid GPA (`#GP` in guest) from unmappable GPA (internal emulation error or shutdown), which is useful for understanding KVM’s split between architectural validation and host mapping failures.
