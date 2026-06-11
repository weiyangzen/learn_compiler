# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/nested_dirty_log_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/nested_dirty_log_test.c`
Validates dirty logging for L2 memory accesses, including TDP aliasing cases where L2 GPA differs from L1 GPA. The test adds a logging memslot over four pages, maps aliased GPAs under TDP, sets guest PTE dirty bits to force writable SPTE creation on read faults, and `test_handle_ucall_sync()` checks which underlying L1 page was dirtied after each L2 read/write/fault stage. Depends on nested SVM/VMX, optional TDP mappings, dirty log API, and intimate knowledge that dirty tracking should record L1 GFNs, not L2 GPAs. Risk is subtlety: it is easy to misread this as checking guest writes only, but read faults with dirty PTEs are also expected to mark dirty.
