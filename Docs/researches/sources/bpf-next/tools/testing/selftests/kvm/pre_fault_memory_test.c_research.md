# Research: sources/bpf-next/tools/testing/selftests/kvm/pre_fault_memory_test.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/pre_fault_memory_test.c`
- Purpose: validates `KVM_PRE_FAULT_MEMORY`, including racing memslot deletion/recreation, partial-range prefault semantics, and behavior for private/protected memory configurations.
- Important symbols/config: `delete_slot_worker()`, `pre_fault_memory()` retry loop handling `EINTR`, expected leftover-byte checks, `__test_pre_fault_memory()` setting up a high-GPA test slot and optionally `KVM_MEM_GUEST_MEMFD`, and `main()` gating on `KVM_CAP_PRE_FAULT_MEMORY`.
- Dependencies/integration/risk/study notes: depends on recent KVM prefault ioctl support, pthread-based memslot racing, and optional x86 protected VM types. Risks are semantic and version-sensitive: the test assumes specific progress/error behavior (`size` shrinks on success, `ENOENT` for beyond-slot/MMIO cases) and uses slot recreation to stabilize results. Study the prefault retry logic; it encodes the expected userspace contract.
