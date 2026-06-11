# Research: sources/bpf-next/lib/radix-tree.h

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/radix-tree.h`
Purpose: tiny private header for helpers shared only with XArray-related code.
Important symbols: declarations for `radix_tree_node_cachep` and `radix_tree_node_rcu_free()`.
Dependencies: forward declarations of `kmem_cache` and `rcu_head`.
Integration role: internal companion to `radix-tree.c`, not a public API surface.
Risks: none beyond being intentionally minimal/private.
Study notes: this file mainly exists to avoid exposing these helpers in broader public headers.
