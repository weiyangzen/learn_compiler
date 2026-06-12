# Chunk Research: chunk_0429ba0e3a45_0004

Source path: `sources/linux/tools/testing/radix-tree/maple.c`
Line range: 20033-26507

## Scope

This chunk is data-heavy test input for the Maple Tree radix-tree test harness. It sits inside `check_erase2_sets()`'s large collection of static `const unsigned long` operation traces used by `check_erase2_testset()`.

The requested range starts mid-array in `set25`, includes all of `set26`, `set27`, `set28`, `set29`, `set30`, `set31`, `set32`, and `set33`, then ends mid-array in `set34`. It contains no function definitions and no direct executable statements beyond static initializer syntax. Its behavioral meaning comes from the surrounding replay interpreter at lines 581-722 and the later calls around lines 33713-33831.

## APIs And Data Defined

- The chunk contributes numeric operation triples to `static const unsigned long set25[]` through `set34[]`.
- Each triple has the form `{ opcode, start, end }`.
- `STORE` means replay a non-NULL value over `[start, end]`; the harness uses `xa_mk_value(start)` as the stored pointer-like value.
- `SNULL` means replay a NULL store over `[start, end]`; this exercises splitting, hole creation, and range removal through `mtree_test_store_range()`.
- `ERASE` means erase one index, using `check_erase(mt, start, xa_mk_value(start))`; although the triple includes an end value, the interpreter's erase path keys off `set[i + 1]`.
- Within this requested line range there are 6,455 visible operation tokens: 4,404 `STORE`, 1,250 `SNULL`, and 801 `ERASE`.
- Chunk-local per-array coverage is partial for `set25` and `set34`; complete for `set26` through `set33`.

Important visible trace themes:

- Repeated high-address VM/VMA-like ranges near user-space canonical address boundaries, for example `140737488347136-140737488351231`.
- Many split-then-store sequences where an existing range is split with `SNULL`, followed by adjacent `STORE` entries that preserve left/right subranges.
- Dense erasure sweeps in `set30`, `set31`, and later `set34`, deleting many adjacent small leaves after prior subdivision.
- Gap-regression cases named by surrounding comments: split-on-NULL followed by delete, retry during rebalancing, deleting all entries from surrounded nodes, losing data when end-node gap movement rewrites `curr`/`next`, empty-node gap movement, and `mas_prev` limit errors.

## Control Flow

The chunk's arrays are consumed by `check_erase2_testset(mt, setN, ARRAY_SIZE(setN))`.

Replay flow for each triple:

1. Build two Maple states, `mas_start` at the start address and `mas_end` at the end address.
2. Call `mas_range_load()` on both ends to discover existing entries and their covered ranges.
3. Switch on the opcode.
4. For `SNULL`, update the expected `entry_count`, then call `mtree_test_store_range(mt, start, end, NULL)`.
5. For `STORE`, compute `value = xa_mk_value(start)`, update the expected count using `mas_ce2_over_count()` when existing ranges are overwritten, then call `mtree_test_store_range(mt, start, end, value)`.
6. For `ERASE`, if the start entry exists, call `check_erase()` at the start index and decrement the expected count.
7. After every triple, call `mt_validate(mt)`, count entries with `mt_for_each()`, count again with `mas_for_each()` under RCU, and assert both counts match `entry_count`.
8. Assert `mtree_load(mas.tree, 0) == NULL`.

Outside this chunk, each array replay is wrapped by tree setup and teardown: `mt_set_non_kernel(...)`, `mas_reset(&mas)`, `mt_init_flags(mt, MT_FLAGS_ALLOC_RANGE)`, `rcu_barrier()`, `mt_validate(mt)`, and `mtree_destroy(mt)`.

## State And Data Effects

- The arrays themselves are immutable static data.
- When replayed, they mutate a `struct maple_tree` configured with `MT_FLAGS_ALLOC_RANGE`.
- Stored values are deterministic `xa_mk_value(start)` objects, so the start address doubles as both range key and test value.
- `SNULL` ranges intentionally create empty spans inside populated ranges; this stresses node splitting, coalescing, metadata updates, and gap accounting.
- `ERASE` ranges stress deletion of individual stored entries after previous range subdivision.
- The harness keeps derived state in `entry_count`, `mas_start`, `mas_end`, `s_entry`, `e_entry`, and range bounds such as `s_min/s_max` and `e_min/e_max`.
- Later validation for some visible arrays performs additional state checks: `set27` expects `mtree_load(mt, 140415537422336)` to be NULL; `set28` performs a reverse empty-area search and checks an aligned result; `set33` performs another reverse empty-area search and checks `mas.last`.

## Dependencies

- Opcode macros: `STORE`, `SNULL`, `ERASE`, and `ec_type_str()`.
- Replay helper: `check_erase2_testset()`.
- Count helper: `mas_ce2_over_count()`.
- Tree walking helpers: `mas_range_load()`, `mas_tree_walk()`, `mas_descend_walk()`, and `mas_node_walk()`.
- Maple Tree APIs and test helpers: `mtree_test_store_range()`, `check_erase()`, `mt_validate()`, `mt_for_each()`, `mas_for_each()`, `mtree_load()`, `mtree_destroy()`, `mt_init_flags()`, `mt_set_non_kernel()`, `mas_empty_area_rev()`, and `rcu_barrier()`.
- XArray encoding: `xa_mk_value()` and `xa_is_zero()`.
- Compile-time dependency: these arrays are under the 64-bit-only `check_erase2_testset()` section, guarded by `#if defined(CONFIG_64BIT)` before the interpreter.

## Risks And Invariants

- Triples must remain aligned. Inserting or deleting one number corrupts every following operation because the interpreter advances by `i += 3`.
- `STORE`, `SNULL`, and `ERASE` are numeric macro values, so replacing opcodes with raw numbers would compile but damage readability and increase review risk.
- The requested range starts and ends mid-array; chunk-local syntax is not standalone C and must not be treated as a complete initializer.
- The operation order is the test. Sorting, deduplicating, normalizing overlapping ranges, or reducing "redundant" stores would remove the historical bug trigger.
- Many ranges intentionally overlap or abut by one address. Off-by-one changes in either `start` or `end` alter whether Maple Tree code splits a node, overwrites a slot, appends an entry, or preserves a gap.
- Erase triples include an end value even though the interpreter erases by start index. Tools that assume `ERASE` is a range erase will misinterpret the test.
- Expected entry counting depends on current tree state before each operation. Any changed earlier triple may make later `entry_count` validation fail even when later lines look unrelated.
- High numeric addresses require 64-bit `unsigned long`; truncation on 32-bit builds would invalidate the traces, which is why this replay path is 64-bit gated.

## Unresolved Cross-Chunk References

- The beginning of `set25` is before line 20033, so this chunk cannot reconstruct the tree state at the first visible operation.
- The end of `set34` is after line 26507, so this chunk cannot describe the final validation state for that array.
- The interpreter and helper implementations are outside this chunk, mainly lines 331-722.
- The calls that replay these arrays and the comments explaining each historical regression are outside this chunk, mainly lines 33713-33831.
- Later arrays `set35` and beyond continue the same VM-generated crash corpus and may share assumptions with `set34`.
