## `sources/bpf-next/tools/testing/radix-tree/maple.c`

This chunk is userspace test code for Linux maple tree behavior, especially erase/range-store paths and RCU-sensitive cases. It adapts kernel test code into userspace by stubbing module macros and including `test.h`, `../shared/maple-shim.c`, and `../../../lib/test_maple_tree.c`.

Important symbols and configuration:
- `RCU_RANGE_COUNT`, `RCU_MT_BUG_ON`: RCU test sizing and a bug macro that also sets `test->stop`.
- `rcu_test_struct2`, `rcu_test_struct3`, `rcu_reader_struct`: shared state for threaded/RCU tests; only definitions are visible in this chunk.
- `check_erase()`: asserts `mtree_test_erase(mt, index)` returns the expected pointer.
- `check_erase_testset()`: deterministic erase/load/insert scenario using a fixed `set[]`; exercises RCU mode, non-kernel allocation behavior via `mt_set_non_kernel()`, node reuse, leaf/root behavior, coalescing, and tree shrinking.
- `STORE`, `SNULL`, `ERASE`: encoded operation types for generated crash reproducer sequences.
- `mas_ce2_over_count()`: estimates how many entries a range overwrite should remove, using maple-state iteration and start/end split cases.
- `mas_node_walk()`, `mas_descend_walk()`, `mas_tree_walk()`, `mas_range_load()`: local tree-walk helpers used by the erase2 tests to independently inspect range coverage rather than relying only on public lookup behavior.
- `check_erase2_testset()`: 64-bit-only test runner for generated operation arrays; applies store/null/erase operations, validates tree structure, compares counts using both `mt_for_each` and `mas_for_each`, and asserts index `0` remains empty.
- `check_erase2_sets()`: begins a large suite of VM/KVM-derived crash reproducer operation arrays (`set`, `set2`, ..., `set10` partially visible).

Dependencies are tightly coupled to kernel maple tree internals exposed through the shim: `struct maple_tree`, `struct ma_state`, `MA_STATE`, `mas_next`, `mas_start`, `mas_slot`, `mas_get_slot`, `mtree_load`, `mtree_test_erase`, `mtree_test_store_range`, `mt_validate`, `mt_for_each`, `mas_for_each`, RCU helpers, xarray value helpers, node type/pivot helpers, and maple entry/node state predicates.

Integration role: this file is not production maple tree logic; it is a userspace regression harness that pulls in kernel test and shim code to reproduce difficult internal states, especially allocation/reuse, coalescing, range overwrite accounting, iterator correctness, and RCU retry behavior. The operation arrays act as minimized or recorded crash reproducers.

Risks and sharp edges:
- The local walker duplicates internal maple traversal semantics; if core internals change, these helpers can become stale and either miss bugs or report false failures.
- `mas_ce2_over_count()` has complex split/count correction logic and an explicit retry cap; count expectations are fragile around zero entries, split ranges, and endpoint overlap.
- Many tests depend on allocation mode manipulation (`mt_set_non_kernel`) and root pointer identity, so allocator behavior is part of the tested surface.
- The chunk is partial: later definitions, actual invocation order, thread bodies, and complete `set10` contents are not visible here.

Study notes:
- Read `check_erase_testset()` first to understand the intended invariants: insert known keys, erase selected keys, validate holes, then stress coalescing and shrinking.
- Then study `mas_range_load()` and its helpers as the independent verification path used by `check_erase2_testset()`.
- The generated arrays should be treated as regression fixtures, not hand-authored examples; their value is in operation ordering and boundary coverage.
