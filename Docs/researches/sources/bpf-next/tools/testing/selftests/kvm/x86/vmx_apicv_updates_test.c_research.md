# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_apicv_updates_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_apicv_updates_test.c`
Purpose: regression test for APICv inhibition/uninhibition and state propagation while L2 toggles between xAPIC and x2APIC. Important symbols: `GOOD_IPI_VECTOR`, `BAD_IPI_VECTOR`, `good_ipis_received`, `l2_guest_code()` switching APIC mode, and `l1_guest_code()` manipulating APIC ID, APIC access page, EOI, and VMX controls. Dependencies/integration: VMX nested helpers, APIC MMIO/MSR helpers, and vCPU stat `irq_injections`. Risks/study notes: the test intentionally scribbles the APIC access page and relies on APICv being disabled or re-enabled at precise points; failures likely indicate stale APICv inhibition state, missing TLB flushes, or incorrect vISR/SVI propagation.
