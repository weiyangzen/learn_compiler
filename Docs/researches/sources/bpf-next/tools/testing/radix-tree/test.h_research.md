# Research: sources/bpf-next/tools/testing/radix-tree/test.h

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/radix-tree/test.h`
Purpose: public test harness header for radix-tree/xarray test programs. Important content is `struct item`, declarations for all helper/test entry points, and prototypes for private radix-tree internals exposed by the shim (`entry_to_node()`, `root_tag_get()`, `node_maxindex()`, `radix_tree_cpu_dead()`, preload state). Integration role: central contract tying user-space test sources to the radix-tree compatibility layer. Study note: `item_kill_tree()` is declared against `struct radix_tree_root *` but implemented over the xarray-compatible interface, underscoring the shared representation.
