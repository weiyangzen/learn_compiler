# Research: sources/bpf-next/tools/testing/selftests/kvm/include/kvm_test_harness.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/kvm_test_harness.h`
- Purpose: convenience macros for one-vCPU kselftest fixtures, generating setup/teardown and test bodies around `vm_create_with_one_vcpu()` and `vcpu_arch_set_entry_point()`.
- Dependencies/integration: sits on top of `kselftest_harness.h` and the generic KVM utility layer, reducing boilerplate in simple functional tests. Risk/study: this is macro metaprogramming, so symbol names and fixture expansion order matter when debugging.
