# Research: sources/bpf-next/scripts/gdb/linux/radixtree.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/radixtree.py`
Implements xarray/radix-tree lookup and slot iteration helpers used for kernel data structures that still expose radix-tree-like traversal needs. Key symbols are `lookup()`, `for_each_slot()`, `RadixTreeIter`, internal-node encoding helpers, and the exported `lx-radix-tree` / `lx_radix_tree_lookup`. It depends on generated constants and `utils` word-size handling. Study note: this module is a bridge between old radix-tree semantics and current `struct xarray` storage, so encoded-entry handling is the main thing to audit when kernel internals change.
