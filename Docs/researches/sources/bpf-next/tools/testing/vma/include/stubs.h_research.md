# Research: sources/bpf-next/tools/testing/vma/include/stubs.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/vma/include/stubs.h`
Purpose: no-op or trivial implementations for large portions of kernel MM infrastructure not modeled in the userspace VMA harness. Important symbols: stubbed lock/unmap/accounting/userfaultfd/ksm/hugetlb/security/file helpers, always-true predicates like `capable()` and `may_expand_vm()`, and empty structs for kernel-only types. Dependencies/integration: paired with `dup.h` so imported `mm/vma*.c` links while tests focus on VMA-logic units rather than full MM side effects. Risks/study notes: many invariants are intentionally erased; tests are only meaningful for code paths that do not require real paging, rmap, locking, or security semantics.
