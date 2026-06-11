# Research: sources/bpf-next/scripts/gdb/linux/vmalloc.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/vmalloc.py`
Implements `lx-vmallocinfo` and a vmalloc-range predicate. Important symbols are `is_vmalloc_addr()` and `LxVmallocInfo.invoke()`, which walks `vmap_nodes[*].busy.head` and prints per-area metadata and flags like `ioremap`, `vmalloc`, and `vmap`. It depends on `mm.page_ops`, generated VM flag constants, and `lists`. Risks are MMU/config sensitivity and incompleteness: it only reports what is reachable through the current `vmap_nodes` busy lists.
