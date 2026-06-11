# Research: sources/bpf-next/tools/testing/selftests/kvm/include/x86/apic.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/apic.h`
- Purpose: x86 APIC helper header with APIC base/MSR constants, register offsets/bitfields, BSP detection, xAPIC MMIO accessors, x2APIC MSR accessors, and guest-side checked write helpers.
- Dependencies/integration: depends on `processor.h` and `ucall_common.h`; guest tests use it to directly drive APIC state and validate faults. Risk/study: `APIC_DEFAULT_GPA` is hardcoded, and the x2APIC safe writers use guest assertions, so failures surface as guest aborts rather than host-side errno paths.
