# Research: sources/bpf-next/mm/vma.c

Source group: `group-004020-e47d0b5e8dfb`
Grouped report: `Docs/researches/groups/group-004020-e47d0b5e8dfb_research.md`

## `sources/bpf-next/mm/vma.c`
- Purpose: main implementation of VMA lifecycle and topology changes: merge, split, shrink/expand, mmap insertion, munmap detachment/cleanup, brk growth, stack expansion, mremap copy support, file/anon linkage, and whole-mm lock aggregation.
- Important symbols: merge path (`vma_merge_existing_range`, `vma_merge_new_range`, `vma_expand`, `commit_merge`, `dup_anon_vma`); split/shrink path (`__split_vma`, `split_vma`, `vma_shrink`); mmap/munmap path (`__mmap_region`, `__mmap_setup`, `__mmap_new_vma`, `__mmap_complete`, `do_vmi_munmap`, `vms_gather_munmap_vmas`, `vms_complete_munmap_vmas`); mremap/copy path (`copy_vma`); stack helpers (`expand_downwards`, `expand_upwards`); lock sweep (`mm_take_all_locks`, `mm_drop_all_locks`).
- Dependencies/integration: deeply coupled to maple tree iteration/storage, anon_vma interval trees, address_space interval trees, hugetlb/THP, KSM, khugepaged, security memory accounting, userfaultfd unmap prep, uprobes, perf mmap notifications, and filesystem mmap hooks.
- Merge semantics: mergeability is constrained by VMA flags, file identity, policy, userfaultfd context, anon name, and anon_vma compatibility. Sticky flags are preserved across merges. Several helpers assume specific iterator positioning, and comments document those preconditions.
- Risks: this file has multiple “point of no return” transitions after VMAs are detached or maple-tree preallocation succeeds. Error handling distinguishes best-effort merge (`give_up_on_oom`) from hard failure. File-backed VMAs with close hooks block removal-based merges. Munmap abort paths can reattach detached VMAs only before PTE teardown crosses the recovery boundary.
- Study notes: the most useful call chains are `mmap_region() -> __mmap_region()` and `__vm_munmap() -> do_vmi_munmap()`. The code is written around maple-tree iteration invariants; understanding `vma_iterator` behavior is prerequisite.
