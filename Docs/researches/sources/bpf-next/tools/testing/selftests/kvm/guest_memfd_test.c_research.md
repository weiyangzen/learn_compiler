# Research: sources/bpf-next/tools/testing/selftests/kvm/guest_memfd_test.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/guest_memfd_test.c`
Purpose: validates guest_memfd host-side semantics and one guest-visible mapping path. Important symbols: mmap/read/write/fallocate/NUMA/collapse/fault helpers, flag matrix via `test_guest_memfd_flags()`, `__test_guest_memfd()`, and guest execution test `test_guest_memfd_guest()`. Dependencies/integration: uses `KVM_CAP_GUEST_MEMFD`, optional `KVM_CAP_GUEST_MEMFD_FLAGS`, `vm_create_guest_memfd()`, `vm_set_user_memory_region2(..., KVM_MEM_GUEST_MEMFD, ...)`, NUMA syscalls, and signal-based SIGBUS expectations. Risks/study notes: behavior is highly flag-dependent (`GUEST_MEMFD_FLAG_MMAP`, `INIT_SHARED`); host mapping must reject MAP_PRIVATE/COW; hugepage collapse is intentionally unsupported even when `MADV_HUGEPAGE` is allowed.
