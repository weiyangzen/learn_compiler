# Chunk Research: chunk_db714267584e_0001

Source path: `sources/linux/tools/testing/radix-tree/maple.c`
Line range: 1-6983

## Scope

This chunk is the opening slice of the userspace maple tree test-suite source. It sets up kernel-module compatibility macros, includes the userspace test harness and maple tree implementation shims, defines RCU test structs used later in the file, implements erase/range-walk verification helpers, and begins the large 64-bit `check_erase2_sets()` regression corpus.

The chunk does not end at a function boundary. It contains the complete `check_erase()`, `check_erase_testset()`, `mas_ce2_over_count()`, `mas_node_walk()`, `mas_descend_walk()`, `mas_tree_walk()`, `mas_range_load()`, and `check_erase2_testset()` definitions, then starts `check_erase2_sets()` and reaches only partway through `set10[]`.

## APIs And Data Defined

- Lines 11-16 define no-op module metadata macros and route `dump_stack()` to `assert(0)` for userspace testing.
- Lines 18-21 include `test.h`, `../shared/maple-shim.c`, and `../../../lib/test_maple_tree.c`, so this source directly compiles in the harness, shim, and generic maple tree tests.
- Lines 23-24 define `RCU_RANGE_COUNT` and `RCU_MT_BUG_ON(test, y)`. The latter records `test->stop = true` before delegating to `MT_BUG_ON`.
- Lines 26-59 define RCU-related state structs:
  - `struct rcu_test_struct2` tracks a tree, thread control flags, seen counters, pause state, indexed ranges, and a dump mutex.
  - `struct rcu_test_struct3` tracks one tree/range pair and stop state.
  - `struct rcu_reader_struct` stores reader role counters and a pointer to `rcu_test_struct2`.
- Lines 64-68 define `check_erase()`, a small assertion wrapper around `mtree_test_erase()`.
- Lines 70-72 define `erase_check_load`, `erase_check_insert`, and `erase_check_erase` helper macros for the local `set[]`/`entry[]` arrays in `check_erase_testset()`.
- Lines 74-326 define `check_erase_testset()`, a targeted erase, append, coalesce, RCU-root replacement, and shrinking-tree test using a 60-entry index set and two alternating entry pointers.
- Lines 331-342 define operation encoding for VM-generated crash reproductions: `STORE`, `SNULL`, `ERASE`, `ec_type_str()`, and `check_erase2_debug`.
- Lines 345-403 define `mas_ce2_over_count()`, an expected-entry-count adjustment helper for range stores/null stores that overwrite multiple existing maple tree entries.
- Lines 415-578 define a local tree-range walk stack: `mas_node_walk()`, `mas_descend_walk()`, `mas_tree_walk()`, and `mas_range_load()`. These inspect maple internals directly to find the range containing `mas->index`.
- Lines 581-722 define `check_erase2_testset()` under `CONFIG_64BIT`, executing triplets from a generated operation array and validating tree content after every operation.
- Lines 726-6983 begin `check_erase2_sets()`. Visible arrays are the short `set`, `set2`, `set3`, `set4`, large `set5` through `set9`, and the start of `set10`. The visible chunk contains 4,593 `STORE` operation lines and 1,636 `ERASE` operation lines; no `SNULL` operation lines appear before line 6983.

## Control Flow

The opening setup is straight-line macro and type definition work. `check_erase()` simply erases one index and asserts the returned pointer matches the expected value.

`check_erase_testset()` starts by registering the current thread for RCU and marking the tree RCU-aware. It inserts four sparse entries, verifies load behavior, erases middle entries under several `mt_set_non_kernel()` allocation-count settings, and checks whether root replacement differs between RCU and non-RCU mode. It then grows a leaf into a larger tree, removes selected entries to exercise coalescing, reinserts a suffix of the test set, and erases forward and backward to check tree shrinking. The final operations reinsert two entries, erase one, and unregister the RCU thread.

The range-load helpers form a manual traversal pipeline:

1. `mas_range_load()` normalizes paused/none states and calls `mas_tree_walk()`.
2. `mas_tree_walk()` starts from the tree root, handles empty/root-pointer cases, descends through nodes, retries if it sees a dead node, and marks missing entries with `MAPLE_NODE_SLOTS`.
3. `mas_descend_walk()` repeatedly decodes the current encoded node, asks `mas_node_walk()` for the offset covering the current index, follows the selected slot, and stops at a leaf.
4. `mas_node_walk()` handles dense nodes as a special case, then searches pivots in non-dense nodes to update `mas->offset` and either output leaf range bounds or narrow the internal-node min/max bounds.

`check_erase2_testset()` loops over an operation array in triplets: opcode, start, end. Before applying each operation it creates `mas_start` and `mas_end`, reads the current entries/ranges at both ends, and updates a local `entry_count` expectation. `STORE` uses `xa_mk_value(start)` as the stored value and calls `mtree_test_store_range()`. `SNULL` stores `NULL` across the range. `ERASE` erases only at `start` through `check_erase()` when an entry is present. After each operation it validates structure, checks non-empty trees have height, counts entries through `mt_for_each()`, counts again through `mas_for_each()` under `rcu_read_lock()`, rejects retry-marker loops, and asserts index 0 remains empty.

`check_erase2_sets()` has no visible execution body in this chunk beyond declarations of `entry`, `start`, and static operation arrays. The actual calls that run these arrays occur far later in the same function outside this chunk.

## State And Data Effects

- `check_erase_testset()` mutates the caller-provided `struct maple_tree` through insert, erase, and root-changing operations. It also changes test harness allocation behavior through `mt_set_non_kernel()`, toggles RCU mode through `mt_set_in_rcu()`, and relies on `rcu_register_thread()`/`rcu_unregister_thread()`.
- The local `root_node` snapshot in `check_erase_testset()` is used to assert whether erase/reinsert operations reuse or replace the root according to `mt_in_rcu(mt)`.
- `mas_node_walk()` mutates `mas->offset`; for internal nodes it also narrows `mas->min` and `mas->max`, while for leaves it writes `range_min`/`range_max`.
- `mas_tree_walk()` mutates `mas->status`, `mas->offset`, and `mas->end`, and can reset to `ma_start` on dead-node retry.
- `mas_range_load()` preserves the original requested index for retry via `mas_set(mas, index)`.
- `check_erase2_testset()` maintains `entry_count` as an expected count of non-null stored ranges, with adjustments for range splitting, overwrites, appends, null stores, and erases. It repeatedly mutates the tested maple tree and validates both structural and iterator-visible state.
- The operation arrays in `check_erase2_sets()` are static const data. They encode historically failing virtual-memory range updates with large 64-bit addresses and are only meaningful when interpreted in opcode/start/end triplets.

## Dependencies

- The file depends on `test.h` for userspace kernel-test compatibility, assertions, RCU/thread shims, and base test definitions.
- It directly includes `../shared/maple-shim.c`, which supplies userspace maple tree/kernel API shims.
- It directly includes `../../../lib/test_maple_tree.c`, which provides helpers used here such as `mtree_test_store_range()`, `mtree_test_erase()`, `check_load()`, `check_insert()`, and `MT_BUG_ON`.
- The internal traversal helpers depend on maple internals and macros/types such as `struct ma_state`, `struct maple_tree`, `struct maple_node`, `struct maple_enode`, `enum maple_type`, `ma_pivots()`, `ma_slots()`, `mas_slot()`, `mas_get_slot()`, `mte_to_node()`, `mte_node_type()`, `ma_dead_node()`, `mte_dead_node()`, `ma_is_dense()`, `ma_is_leaf()`, `mt_pivots[]`, `MAPLE_NODE_SLOTS`, `mas_start()`, `mas_root()`, `mas_data_end()`, `mas_set()`, and status predicates.
- The range regression runner depends on XArray value helpers (`xa_mk_value()`, `xa_is_zero()`), iterator APIs (`mt_for_each`, `mas_for_each`), validation/debug APIs (`mt_validate()`, `mt_height()`, `mt_dump()`, `pr_err()`), RCU read-side calls, and `ULONG_MAX`.
- The large address arrays are gated by `#if defined(CONFIG_64BIT)`, so the visible KVM/VM regression corpus is intended only for 64-bit builds.

## Risks And Invariants

- The operation arrays must remain aligned in opcode/start/end triplets. Inserting or deleting a single scalar corrupts every subsequent operation.
- `check_erase2_testset()` assumes each array size is a multiple of three. This is not asserted locally in the visible code.
- `ERASE` handling checks only `s_entry` and erases `start`; if a triplet's `end` differs, the code still models a single-index erase. That appears intentional for these reproducer arrays but is easy to misread.
- `mas_ce2_over_count()` appears to test `xa_is_zero(s_entry)` inside a loop that advances `entry`, not `xa_is_zero(entry)`. If intentional, it is modeling retry behavior at the starting entry; if accidental, it can skew overwrite counts or retry-loop behavior.
- `mas_node_walk()` and `mas_descend_walk()` intentionally read internal node pivots/slots and dead-node markers. Changes to maple node layout or RCU dead-node semantics can invalidate these helpers even if public APIs still work.
- Dense-node handling sets `mas->offset = mas->index = mas->min`, which couples the state index to the current lower bound. That is an internal invariant sensitive to dense tree semantics.
- `check_erase_testset()` asserts root replacement behavior differs under RCU. Any allocator or RCU policy change can break this test without changing lookup correctness.
- The visible `check_erase2_sets()` arrays include comments identifying historically fragile cases, including "VM Generated Crashes" and an operation sequence that "caused issues when lowering the efficiency." Those comments indicate the constants are regression artifacts, not arbitrary sample data.
- Because line 6983 falls inside `set10[]`, this chunk is not syntactically complete in isolation. A chunk-local parser will see an unterminated static array and function.

## Unresolved Cross-Chunk References

- `check_erase2_sets()` continues after line 6983. The remainder of `set10[]`, later arrays `set11[]` through `set43[]`, and the code that invokes `check_erase2_testset()` are outside this chunk.
- The closing `#endif` for the `CONFIG_64BIT` block is outside this chunk.
- Later RCU stress helpers referenced by the opening structs and `RCU_MT_BUG_ON` are outside this chunk.
- The top-level test entry points that call `check_erase_testset()` and `check_erase2_sets()` are outside this chunk.
- Full semantics of helper macros and maple internals must be resolved from included files and kernel maple tree implementation code, not from this chunk alone.
