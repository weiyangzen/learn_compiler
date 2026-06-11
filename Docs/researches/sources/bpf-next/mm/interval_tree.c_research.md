# Research: sources/bpf-next/mm/interval_tree.c

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/interval_tree.c`
Instantiates interval-tree code for two MM uses: file-backed VMA overlap lookup in `mapping->i_mmap`, and anon-vma-chain overlap lookup. It relies on `INTERVAL_TREE_DEFINE(...)` macros rather than handwritten tree logic.

Key symbols are `vma_interval_tree`, `vma_interval_tree_insert_after()`, and the anon-vma wrappers `anon_vma_interval_tree_insert/remove/iter_*`. Dependencies are `linux/interval_tree_generic.h`, `struct vm_area_struct`, `struct anon_vma_chain`, and `vma_last_pgoff()` from broader mm headers.

Integration role is fast overlap queries for reverse mapping and file mapping management. Risk is tree augmentation correctness: `rb_subtree_last` must be updated carefully, especially in `vma_interval_tree_insert_after()`, which assumes equal start pgoff and manually walks the right subtree. Study note: the file is small because the generic macro does most of the heavy lifting.
