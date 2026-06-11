# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_evmcs.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_evmcs.c`
Comprehensive nested Hyper-V eVMCS test covering enablement, save/restore, forced NMI exit, enlightened MSR bitmap semantics, direct nested TLB flush hypercalls, synthetic vmexit, and invalid `vmptrld`. `guest_code()` and `l2_guest_code()` form a stageful protocol; host repeatedly saves/restores VM state with `vcpu_save_state()`/`vcpu_load_state()` to ensure `KVM_STATE_NESTED_EVMCS` survives recreation. Dependencies are substantial: Hyper-V MSRs, vp assist pages, partition assist pages, VMX helpers, nested-state ABI, and exception handlers. Main risk is complexity: many stages assume exact VMCS/eVMCS cache synchronization behavior.
