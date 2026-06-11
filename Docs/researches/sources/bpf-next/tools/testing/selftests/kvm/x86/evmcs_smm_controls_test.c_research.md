# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/evmcs_smm_controls_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/evmcs_smm_controls_test.c`
Targets a nested VMX + eVMCS + SMM corner case: after SMI/RSM, `vmx_leave_smm()` must validate cached `vmcs12` controls before re-entering nested guest mode. The guest enables Hyper-V enlightenments, launches L2, host injects SMI, mutates `pin_based_vm_exec_control` in the eVMCS page to an invalid combination (`VIRTUAL_NMIS` without `NMI_EXITING`), forces cache synchronization via `KVM_GET_NESTED_STATE`, then expects `KVM_EXIT_SHUTDOWN` on resume. Depends on `smm.h`, `hyperv.h`, `vmx.h`, nested-state ABI, and raw SMRAM setup. Risk is high coupling to specific nested VMX/eVMCS caching behavior; it is more of a regression guard than a general feature probe.
