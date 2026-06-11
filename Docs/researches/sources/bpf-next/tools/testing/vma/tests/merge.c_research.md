# Research: sources/bpf-next/tools/testing/vma/tests/merge.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vma/tests/merge.c`
- Purpose: exhaustive userland test coverage for VMA merge/split/expand/shrink paths, especially `vma_merge_new_range()`, `merge_existing()`, `vma_expand()`, `vma_shrink()`, and `vma_merge_extend()`.
- Important symbols: helper wrappers `merge_new()`, `expand_existing()`, `vmg_set_range()`, `vmg_set_range_anon_vma()`, `try_merge_new_vma()`; top-level tests like `test_merge_new()`, `test_merge_existing()`, `test_vma_merge_with_close()`, `test_dup_anon_vma()`, `test_vmi_prealloc_fail()`.
- Dependencies: relies on the VMA test harness types/macros (`struct vma_merge_struct`, `VMA_ITERATOR`, `ASSERT_*`, `alloc_and_link_vma()`, `cleanup_mm()`, `dummy_anon_vma`, maple tree helpers). It assumes kernel-like VMA semantics are reproduced in userspace shims.
- Integration role: this is the behavioral contract for merge logic. It documents expected downgrade behavior when full merges are blocked by `vm_ops->close`, sticky flags, anon_vma incompatibility, or special flags.
- Risks: dense stateful setup means failures are easy to misdiagnose; many tests mutate iterator and merge state manually, so regressions in helper setup can cascade. Comments also note one historical ambiguity where a close-hook rejection was previously surfaced like OOM.
- Study notes: the most valuable cases are partial-merge fallback rules, sticky-flag propagation, anon_vma cloning/unlink-on-failure, and “delete-neighbor only if safe” semantics.
