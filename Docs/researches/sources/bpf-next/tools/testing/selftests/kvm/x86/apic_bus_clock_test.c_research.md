# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/apic_bus_clock_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/apic_bus_clock_test.c`
Exercises `KVM_CAP_X86_APIC_BUS_CYCLES_NS` by programming APIC timer registers and measuring effective frequency across all legal `APIC_TDCR` divide values, for both xAPIC and x2APIC. Core symbols are `tdcrs[]`, `apic_guest_code()`, and `run_apic_bus_clock_test()`; the test also asserts that setting the cap after vCPU creation fails with `EINVAL`. It depends on APIC helper APIs and guest `rdtsc()` timing. Main study point is the frequency derivation formula from `TMICT/TMCCT` delta and TSC elapsed time; main risk is timing jitter, handled by a 5% tolerance.
