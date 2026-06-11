# Research: sources/bpf-next/tools/testing/vma/tests/vma.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/testing/vma/tests/vma.c`
- Purpose: tests low-level VMA flag bitmap APIs plus `copy_vma()` behavior.
- Important symbols: `compare_legacy_flags()` bridges old `vm_flags_t` and new `vma_flags_t`; tests cover set/clear/test/any/all/diff/and/count helpers, word-level helpers for wide flag sets, and `test_copy_vma()`.
- Dependencies: relies on macros like `mk_vma_flags()`, `ASSERT_FLAGS_*`, `legacy_to_vma_flags()`, `vma_flags_to_legacy()`, and structures `vm_area_struct` / `vm_area_desc`.
- Integration role: acts as regression protection for the flag-type migration and compatibility layer with legacy kernel flag encoding.
- Risks: conditional logic under `NUM_VMA_FLAG_BITS > 64` means some paths only compile/test in wider configurations; portability depends on bitmap layout assumptions.
- Study notes: `test_vma_flags_unchanged()` is the key compatibility test, while `test_copy_vma()` shows that copying may trigger merge into an adjacent VMA rather than always creating a distinct object.
