# Research: sources/bpf-next/tools/testing/selftests/kvm/coalesced_io_test.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/coalesced_io_test.c`
Purpose: verifies coalesced MMIO/PIO ring semantics, exit behavior when the ring fills, and fallback to normal exits when coalescing is disabled. Important symbols: `kvm_coalesced_io`, guest loop emitting MMIO and x86 PIO writes, `vcpu_run_and_verify_io_exit()`, `vcpu_run_and_verify_coalesced_io()`, and `test_coalesced_io()`. Dependencies/integration: depends on `KVM_CAP_COALESCED_MMIO`, optionally `KVM_CAP_COALESCED_PIO`, the run-page-relative coalesced ring, and `kvm_vm_register/unregister_coalesced_io()`. Risks/study notes: ring sizing is derived from host `PAGE_SIZE`, not guest size; KVM intentionally keeps one ring entry free; PIO coverage is x86-only but the shared struct keeps the field cross-arch to simplify the test.
