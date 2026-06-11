# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/set_sregs_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/set_sregs_test.c`
Purpose: regression test for `KVM_SET_SREGS`, especially illegal `IA32_APIC_BASE` values and unsupported control-register bits. Important symbols: `TEST_INVALID_CR_BIT`, `KVM_ALWAYS_ALLOWED_CR4`, `calc_supported_cr4_feature_bits()`, and `test_cr_bits()` which checks both acceptance of supported CR4 bits and rejection of unsupported/reserved ones. Dependencies/integration: uses CPUID-derived feature probes from the selftest helpers and both barebones and fully initialized VM creation paths. Risks/study notes: the test couples guest CPUID exposure to accepted CR4 state, so it doubles as an ABI check that KVM enforces guest-visible capabilities even when userspace has not explicitly installed CPUID.
