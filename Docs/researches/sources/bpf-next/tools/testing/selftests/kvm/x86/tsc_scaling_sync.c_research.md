# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/tsc_scaling_sync.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/tsc_scaling_sync.c`
Purpose: stress test for TSC scaling/offset synchronization across many vCPUs created in parallel. Important symbols: `NR_TEST_VCPUS`, shared guest variable `tsc_sync`, one-time first-vCPU `MSR_IA32_TSC` offset setup, and the guest loop that reports when a local TSC goes backwards relative to the shared value. Dependencies/integration: requires `KVM_CAP_VM_TSC_CONTROL`, sets VM-wide TSC frequency via `KVM_SET_TSC_KHZ`, and uses a spinlock only around `vm_vcpu_add()`. Risks/study notes: the test is concurrency-heavy and failure-oriented; it looks for monotonicity violations, not exact skew bounds.
