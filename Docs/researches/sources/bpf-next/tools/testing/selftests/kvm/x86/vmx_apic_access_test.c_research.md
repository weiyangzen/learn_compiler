# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_apic_access_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_apic_access_test.c`
Purpose: VMX nested test for APIC-access virtualization, covering both a valid backed APIC-access GPA and an unmapped but guest-physical-valid GPA that KVM cannot handle. Important symbols: `l1_guest_code()` enabling `SECONDARY_EXEC_VIRTUALIZE_APIC_ACCESSES`, `APIC_ACCESS_ADDR`, and host-side detection of `KVM_EXIT_INTERNAL_ERROR` once the unbacked GPA is used. Dependencies/integration: VMX helpers, APIC-access page preparation via `prepare_virtualize_apic_accesses()`, and nested launch/resume flow. Risks/study notes: the internal-error expectation is explicitly described as a KVM limitation, not an architectural requirement.
