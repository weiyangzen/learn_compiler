# Research: sources/bpf-next/tools/testing/selftests/kvm/set_memory_region_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/set_memory_region_test.c`
- Purpose: cross-arch memslot UAPI test suite; generic parts validate invalid flags and max slot count, while x86-specific parts stress moving/deleting in-use memslots, guest_memfd/private memory regions, and MMIO during exception vectoring.
- Key pieces: generic helpers probe `KVM_SET_USER_MEMORY_REGION` vs `_REGION2`, supported flag masks, and `KVM_CAP_NR_MEMSLOTS`; x86 code spins a guest on a mapped GPA, runs the vCPU in a thread, and mutates or deletes the backing memslot to force MMIO or shutdown/internal-error behavior; protected-VM tests validate `KVM_MEM_GUEST_MEMFD` binding rules and overlap rejection.
- Dependencies / risks / notes: heavily capability-gated (`KVM_CAP_GUEST_MEMFD`, `KVM_CAP_VM_TYPES`, `KVM_CAP_DISABLE_QUIRKS2`, etc.); move/delete tests are timing-sensitive and rely on sleeps/semaphores, so they are the most failure-prone pieces; for study, separate the generic memslot-validation half from the x86 race/protected-VM half.
