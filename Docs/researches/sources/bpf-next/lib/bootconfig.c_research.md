# Research: sources/bpf-next/lib/bootconfig.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/bootconfig.c`
- Purpose: parser and in-memory tree builder for Extra Boot Config (XBC) text.
- Important symbols: global init-state buffers (`xbc_nodes`, `xbc_data`, error fields); public accessors like `xbc_get_info()`, `xbc_root_node()`, `xbc_node_find_subkey()`, `xbc_node_find_value()`, `xbc_node_find_next_leaf()`, `xbc_init()`, `_xbc_exit()`; parser helpers for keys, values, arrays, braces, and validation.
- Dependencies/config: dual-mode kernel/userspace build style; kernel mode uses `memblock_alloc/free`, optional embedded bootconfig symbols, and `bootconfig.h` node macros/flags like `XBC_KEY`, `XBC_VALUE`, `XBC_DEPTH_MAX`.
- Integration role: loads boot-time hierarchical config into a compact node array with string offsets, then exposes traversal/query helpers.
- Risks: all parser state is global and init-time only; key depth/length and node/data count are capped; syntax handling is custom and strict around quotes/operators/braces.
- Study notes: parser builds a sibling/child tree rather than recursive objects. Read `xbc_parse_tree()` plus `xbc_verify_tree()` to see accepted grammar and invariants.
