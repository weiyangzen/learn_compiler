# Research: sources/bpf-next/tools/testing/selftests/kvm/s390/cmma_test.c

Source group: `group-004627-2608c4c4fd28`
Grouped report: `Docs/researches/groups/group-004627-2608c4c4fd28_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/s390/cmma_test.c`
- Purpose: validates s390 CMMA migration behavior: enabling CMMA, migration-mode gating, dirty-tracking requirements, `KVM_S390_GET_CMMA_BITS`, and hole-skipping semantics across memslots.
- Key pieces: guest assembly uses `ESSA` to dirty CMMA metadata (`guest_do_one_essa()`, `guest_dirty_test_data()`); host setup creates a main memslot plus a discontiguous test memslot, enables CMMA/migration/dirty logging, and queries CMMA state via `vm_get_cmma_bits()` / `query_cmma_range()`; assertions focus on returned `start_gfn`, `count`, and `remaining`.
- Dependencies / risks / notes: tightly bound to s390 VM attrs (`KVM_S390_VM_MEM_ENABLE_CMMA`, migration attrs, `KVM_S390_GET_CMMA_BITS`); hardcoded intercept details in `assert_exit_was_hypercall()` and expected stable-state byte values make it ABI-sensitive; the most important behavior is that migration mode turns off automatically when a memslot lacks dirty logging.
