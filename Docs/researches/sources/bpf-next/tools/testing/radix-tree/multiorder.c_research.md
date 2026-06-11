# Research: sources/bpf-next/tools/testing/radix-tree/multiorder.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/radix-tree/multiorder.c`
Purpose: userspace tests for multi-order radix-tree/xarray entries, including plain iteration, marked iteration, and concurrent iteration/load races. Key symbols are `item_insert_order()`, `multiorder_iteration()`, `multiorder_tagged_iteration()`, `multiorder_iteration_race()`, and `load_race()`, with heavy use of `XA_STATE*`, `xas_for_each*`, RCU helpers, and pthreads. Integration role: validates that multi-slot entries preserve index masking, node shift, tags, and lookup safety under concurrent insert/delete; risks are the global unsynchronized `stop_iteration` flag and tight coupling to internal node layout/RCU behavior. Study note: the code intentionally mixes `struct xarray *` and `struct radix_tree_root *`, reflecting the radix-tree-on-xarray compatibility layer used by these tests.
