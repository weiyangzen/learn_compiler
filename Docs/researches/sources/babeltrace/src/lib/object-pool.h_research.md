# Research: sources/babeltrace/src/lib/object-pool.h

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/object-pool.h`
Purpose: defines the generic object-pool contract and inline fast paths for checkout/recycle. Important symbols are `struct bt_object_pool`, `bt_object_pool_create_object()`, and `bt_object_pool_recycle_object()`. Integration role: performance-critical infrastructure reused by graph messages and trace IR objects; risks are that recycled objects get `ref_count = 1` without deeper reinit, so each caller must fully clear object-specific state before returning to pool.
