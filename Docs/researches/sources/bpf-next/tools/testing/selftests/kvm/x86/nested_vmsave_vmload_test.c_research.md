# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/nested_vmsave_vmload_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/nested_vmsave_vmload_test.c`
SVM-only test for nested `VMSAVE`/`VMLOAD`, their intercepts, and the meaning of GPA operands with/without `SVM_MISC2_ENABLE_V_VMLOAD_VMSAVE`. It allocates two VMCBs, arranges L2 GPA aliasing via NPT so one operand can resolve either as direct L1 GPA or translated L2 GPA, checks intercept exit codes first, then runs functional flows where L2 saves `MSR_KERNEL_GS_BASE`, host mutates the expected VMCB, and L2 verifies `VMLOAD` restores the mutated value. Depends on NPT/TDP, SVM intercept bits, and direct VMCB memory inspection. Main study point is operand-address interpretation changing with `misc_ctl2`.
