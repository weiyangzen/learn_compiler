# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/nested_close_kvm_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/nested_close_kvm_test.c`
Regression guard ensuring userspace can exit with open KVM fds while an L2 guest is active without “something bad” happening in kernel teardown. Guest enters L2 via VMX or SVM and exits to L0 on a fixed I/O port; host stops once that I/O occurs and intentionally does no extra cleanup logic beyond process exit path. Depends on nested virt support and port-I/O exits. Study note: the absence of more assertions is intentional; this is a crash/teardown safety test.
