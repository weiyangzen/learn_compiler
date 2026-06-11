# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/max_vcpuid_cap_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/max_vcpuid_cap_test.c`
ABI test for `KVM_CAP_MAX_VCPU_ID`. It creates a bare VM, reads the supported max, verifies setting above host max fails, verifies interaction with `KVM_SET_BOOT_CPU_ID`, ensures the cap is one-shot, rejects out-of-range and high-32-bit-nonzero vCPU IDs, and accepts a valid ID `0`. Depends only on VM-level capabilities and raw ioctls. Study note: this is a pure control-plane validation, not a guest-execution test.
