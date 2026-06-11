# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/xapic_state_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/xapic_state_test.c`
Purpose: validates APIC ICR readback/state behavior in xAPIC and x2APIC modes, plus APIC ID transitions and x2APIC ID immutability. Important symbols: `xapic_guest_code()`, `x2apic_guest_code()`, `test_icr()`, `test_apic_id()`, `test_x2apic_id()`, and `X2APIC_RSVD_BITS_MASK`. Dependencies/integration: depends on LAPIC get/set ioctls, APIC base MSR writes, xAPIC/x2APIC helpers, and optionally AMD AVIC parameter detection. Risks/study notes: the file encodes vendor-specific exceptions, especially AVIC errata around ICR busy and ICR2 handling; it is part ABI test, part documentation of tolerated divergence.
