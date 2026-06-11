# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_rule.c

Source group: `group-002574-c6570241bf17`
Grouped report: `Docs/researches/groups/group-002574-c6570241bf17_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_rule.c`
**Purpose.** Creates and destroys rules by translating match values plus actions into concrete STE chains, handling hash collisions, table growth/rehash, action STE extension, and per-domain RX/TX/FDB insertion/removal.

**Important symbols/configuration.** `DR_RULE_MAX_STES_OPTIMIZED` enables small on-stack STE arrays when frame limits allow; otherwise rule creation allocates dynamically. `dr_rule_verify()` copies match parameters and enforces `value & ~mask == 0` for each enabled criteria block. `dr_rule_handle_ste_branch()` is the core insertion step: hash, match existing tag, optionally rehash, or append a collision STE. Rehash uses `dr_rule_rehash_*()` helpers to allocate a larger hash table, copy miss lists, rewrite previous pointers, and send updates. `dr_rule_handle_action_stes()` appends extra STEs when actions cannot fit in the matcher STE count.

**Dependencies.** Uses matcher state from `dr_matcher.c`, STE primitives from `dr_ste.c`, action encoders via `mlx5dr_actions_build_ste_arr()`, send-info helpers from `dr_send.c`, Linux list/refcount helpers, and device/domain lock APIs.

**Integration role.** This is the runtime rule insertion/removal engine layered on top of matchers. It is responsible for turning precompiled builder plans into live steering table entries and for keeping matcher/rule refcounts and debug hooks consistent.

**Risks.** Collision/rehash paths are stateful and failure-prone: partial updates must preserve miss chains, next-table pointers, and refcounts. Duplicate-rule detection only triggers at the last STE in the chain, so correctness depends on identical previous-chain traversal. `dr_rule_skip()` has FDB-specific direction logic that can silently suppress one side of RX/TX insertion. Cleanup paths are long and easy to regress.

**Study notes.** Follow the lifecycle in order: verify params, select builder set by IP version, build STE bytes, insert per builder, append action STEs, send updates in reverse or forward order depending on dependency direction. The miss-list model is essential for understanding collisions.
