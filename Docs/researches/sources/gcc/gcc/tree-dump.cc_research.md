# Research: sources/gcc/gcc/tree-dump.cc

## Purpose
This file implements GCC’s generic tree dump engine: a breadth-first, index-based serializer for tree IR nodes. It prints node summaries, queues referenced children for later emission, tracks already-seen nodes, and delegates language-specific embellishment to `lang_hooks.tree_dump.dump_tree`.

## Important APIs/Data Structures
- Private queueing helpers:
  - `queue`
  - `dump_index`
  - `dequeue_and_dump`
  - `dump_new_line`
  - `dump_maybe_newline`
- Public dump helpers:
  - `queue_and_dump_index`
  - `queue_and_dump_type`
  - `dump_pointer`
  - `dump_int`
  - `dump_string`
  - `dump_string_field`
  - `dump_flag`
  - `dump_node`
- `dump_info` from `tree-dump.h` holds output stream, dump flags, node numbering state, queue state, and the `splay_tree` of visited nodes.
- `dump_node_info` records per-node dump index and whether a node should be treated as `binfo`.

## Control Flow
- `dump_node` initializes a `dump_info` instance, creates a splay tree keyed by node address, queues the root node, then repeatedly calls `dequeue_and_dump` until the queue drains.
- `queue_and_dump_index` is the main child-reference helper. It either reuses an existing node index or enqueues a new node, then prints the reference inline in the current record.
- `dequeue_and_dump` removes one queued node, prints its header, classifies it by tree code and tree-code class, and emits fields based on a large switch over GCC IR node kinds.
- Common patterns are handled generically first:
  - expression classes queue operands
  - declarations print names, mangled names, type, scope, source location, and chaining
  - types print qualifiers, name, main variant, size, and alignment
  - constants print their type
- Language-specific hooks can short-circuit further printing by returning true from `lang_hooks.tree_dump.dump_tree`.
- Formatting helpers enforce a stable aligned multi-column layout using `SOL_COLUMN`, `EOL_COLUMN`, and `COLUMN_ALIGNMENT`.

## Dependencies
- Core tree interfaces: `tree.h`, `tree-iterator.h`, `tree-pretty-print.h`.
- Dump declarations: `tree-dump.h`.
- Language hooks: `langhooks.h`.
- Low-level support: `splay_tree` and GCC allocation helpers from the included system/core headers.

## Integration Points
- Used by generic node dumping paths and as a fallback textual representation in tree diagnostics.
- `default_tree_printer` in `tree-diagnostic.cc` falls back to `dump_generic_node`, which lives in the same ecosystem of tree pretty-printing and dumping.
- Language front ends can extend dump detail through `lang_hooks.tree_dump.dump_tree` and `lang_hooks.tree_dump.type_quals`.

## Risks
- Identity is pointer-based. Shared nodes are intentionally deduplicated by address, but accidental node reuse or invalid pointers would corrupt the dump graph.
- The implementation is a very large tree-code switch; new tree codes can silently dump with minimal detail if this file is not updated.
- String and location printing use compact fixed formatting, so very long identifiers or file names may reduce readability.
- `TDF_SLIM` and related flags materially change output shape; tooling consuming dumps must understand which flags were enabled.

## Test/Build Signals
- Build signal: this file is central to textual tree dumps, so changes often surface in GCC tests that compare `-fdump-tree-*` output.
- Runtime signal: stable `@<index>` references, aligned field columns, and repeated-node deduplication indicate the queue/splay-tree machinery is working.
- Extension signal: if a front end updates `lang_hooks.tree_dump.dump_tree`, this file should still supply the common framing and fallback behavior.
