# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/fix_hypercall_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/fix_hypercall_test.c`
Checks the `KVM_X86_QUIRK_FIX_HYPERCALL_INSN` behavior: KVM may patch a mismatched hypercall instruction (`vmcall` vs `vmmcall`) to the host-native one unless the quirk is disabled. The guest installs a `#UD` handler, copies the “wrong” opcode into `hypercall_insn`, executes `KVM_HC_SCHED_YIELD`, and then asserts either successful patching or `-EFAULT` with unchanged bytes. It uses the selftest harness macros (`KVM_ONE_VCPU_TEST_*`) and `KVM_CAP_DISABLE_QUIRKS2`. Main risk is host-vendor dependence and implicit reliance on KVM instruction patching side effects.
