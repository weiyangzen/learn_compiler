# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/triple_fault_event_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/triple_fault_event_test.c`
Purpose: tests injection of a triple-fault event into L2 via `KVM_VCPUEVENT_VALID_TRIPLE_FAULT` and verifies resulting nested behavior on VMX and SVM. Important symbols: `ARBITRARY_IO_PORT`, `l1_guest_code_vmx()`, `l1_guest_code_svm()`, and host-side event injection after the first L2 I/O exit. Dependencies/integration: requires `KVM_CAP_X86_TRIPLE_FAULT_EVENT`, uses `vcpu_events_get/set()`, and diverges by backend: VMX expects L2 `EXIT_REASON_TRIPLE_FAULT`; SVM expects L1 shutdown. Risks/study notes: this is explicitly backend-dependent and tests nested semantics rather than general guest triple-fault handling.
