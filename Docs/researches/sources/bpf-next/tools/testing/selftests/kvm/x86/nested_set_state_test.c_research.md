# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/nested_set_state_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/nested_set_state_test.c`
Extensive negative and positive testing of `KVM_SET_NESTED_STATE` and `KVM_GET_NESTED_STATE` for both VMX and SVM. It builds synthetic `struct kvm_nested_state` buffers, mutates format/flags/size/alignment/VMXON-VMCS/VMCB fields, checks expected `EINVAL`/`EFAULT`, toggles guest VMX/SVM enablement via CPUID/EFER, and validates returned state after leaving nested mode. Dependencies include `KVM_CAP_NESTED_STATE`, optional eVMCS capability, and precise ABI field semantics like `VMCS12_REVISION`. Risk is that this file encodes ABI policy more than hardware behavior; changes in accepted state shapes will require synchronized updates.
