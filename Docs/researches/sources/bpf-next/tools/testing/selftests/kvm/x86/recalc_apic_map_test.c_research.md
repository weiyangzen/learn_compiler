# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/recalc_apic_map_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/recalc_apic_map_test.c`
Purpose: race/regression test for `kvm_recalculate_apic_map()` by hammering LAPIC state updates while another vCPU repeatedly toggles APIC base state. Important symbols: `race()` thread issuing `KVM_SET_LAPIC`, `LAPIC_X2APIC`, `MAX_XAPIC_ID`, and the max-vCPU allocation in `main()`. Dependencies/integration: relies on LAPIC ioctls and APIC base MSR writes through the selftest VM/vCPU wrappers. Risks/study notes: this is primarily a crash/race reproducer; it asserts little beyond “survive for TIMEOUT seconds,” so failures are expected to manifest as hangs, crashes, or kernel warnings rather than explicit logical mismatches.
