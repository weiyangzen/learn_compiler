# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/cpuid_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/cpuid_test.c`
Covers KVM CPUID get/set ABI stability and guest-visible consistency. `guest_main()` checks every advertised entry with `__cpuid()`, `compare_cpuids()` masks dynamic bits (`OSXSAVE`, `OSPKE`, XSAVE size), `set_cpuid_after_run()` verifies that unmodified CPUID can be reinstalled after `KVM_RUN` but feature/MAXPHYADDR mutations are rejected, and `test_get_cpuid2()` checks `E2BIG` behavior. Depends on selftest CPUID helpers and `KVM_GET_CPUID2`/`KVM_SET_CPUID2`. Risks are dynamic architectural bits changing with CR4 state and the assumption that KVM’s entry ordering is stable enough for entry-by-entry comparison.
