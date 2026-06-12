# Chunk Research: chunk_a151bac8474b_0002

Source: `sources/linux/tools/testing/radix-tree/maple.c`
Line range: 6984-13552

## Overview

This chunk is a contiguous middle slice of the large `static const unsigned long set[]` table declared inside `check_erase2_sets()`. The table is part of the "VM Generated Crashes" regression tests and encodes replay operations for Maple Tree range store, null-store, and erase behavior. The chunk starts mid-sequence at:

```c
ERASE, 139801685483520, 139801685483520,
```

and ends mid-sequence at:

```c
STORE, 140175942696960, 140175985139711,
```

Within this line range there are 6,569 table rows, each row contributing one operation triple. The visible operation mix is approximately:

- `STORE`: 4,962 operations
- `SNULL`: 634 operations
- `ERASE`: 943 operations

The address range visible in this chunk spans from low user-space style values such as `4194304` up to `140737488351231`.

## APIs And Data Contracts

The chunk does not define callable APIs. Its effective API is the `set[]` data contract consumed by `check_erase2_testset(mt, set, ARRAY_SIZE(set))`.

Each operation is encoded as three consecutive `unsigned long` values:

- `set[i]`: operation code, one of `STORE`, `SNULL`, or `ERASE`
- `set[i + 1]`: inclusive start index
- `set[i + 2]`: inclusive end index

The opcode macros are defined earlier in the file:

- `STORE` means store a non-NULL value over the inclusive range.
- `SNULL` means store `NULL` over the inclusive range through the range-store test path.
- `ERASE` means erase/check a range or entry through the erase helper path.

For `STORE`, `check_erase2_testset()` creates a payload with `xa_mk_value(set[i + 1])`, so stored entries are deterministic and tied to the range start. For `SNULL`, the helper passes `NULL` as the stored value. For `ERASE`, the helper calls `check_erase(mt, set[i + 1], xa_mk_value(set[i + 1]))` when a start entry exists.

## Control Flow

This chunk is replayed only through the enclosing test harness:

1. `maple_tree_tests()` eventually calls `regression_tests()`.
2. `regression_tests()` calls `check_erase2_sets(&tree)`.
3. `check_erase2_sets()` initializes a Maple Tree and passes this table to `check_erase2_testset()`.
4. `check_erase2_testset()` iterates over `set[]` in steps of three.
5. For each triple, it probes the current tree at the start and end with `mas_range_load()`, updates an expected `entry_count`, performs the requested operation, then validates the tree.

Per operation validation includes:

- `mt_validate(mt)` after every operation.
- Ensuring a non-empty expected tree has height.
- Counting entries with `mt_for_each()`.
- Counting entries with `mas_for_each()` under `rcu_read_lock()`.
- Ensuring index `0` remains empty via `mtree_load(mas.tree, 0) == NULL`.

Because this chunk begins and ends inside the table, its operations rely on tree state created by preceding rows and leave state for following rows.

## State Effects

The chunk mutates only the Maple Tree under test when replayed. The table itself is `static const`.

Visible state patterns include:

- Repeated decomposition of larger stored ranges into smaller adjacent ranges.
- Single-index erases such as `ERASE, x, x` used to force boundary splitting.
- Whole-range erases and null stores that remove or clear previously stored spans.
- Dense sequences around high virtual-address-like ranges near `1407...`, heap-like ranges around `94...`, and lower process-map-like ranges such as `4194304`.
- Long tail sequences where many `STORE` operations repeatedly extend or overwrite ranges ending at `140175985139711`, likely stressing repeated left-boundary movement and parent/leaf gap accounting.

The expected entry count is not stored in the table. It is derived dynamically by `check_erase2_testset()` using current start/end entries, node offsets, range bounds, and `mas_ce2_over_count()`.

## Dependencies

This data chunk depends on declarations and helpers outside the line range:

- Opcode macros `STORE`, `SNULL`, and `ERASE`.
- `check_erase2_sets()` and the full `set[]` declaration that encloses the chunk.
- `check_erase2_testset()` as the replay engine.
- Maple Tree APIs and helpers: `mtree_test_store_range()`, `check_erase()`, `mas_range_load()`, `mas_next()`, `mt_validate()`, `mt_for_each()`, `mas_for_each()`, `mtree_load()`, `mt_height()`, and `mt_slot_count()`.
- XArray value helpers such as `xa_mk_value()` and `xa_is_zero()`.
- RCU wrappers used during iterator validation.

The chunk is compiled only under the surrounding `#if defined(CONFIG_64BIT)` section.

## Risks And Edge Cases

- Chunk boundaries are semantic hazards: line 6984 follows a `STORE` at line 6983, and line 13552 is followed by more `STORE` rows. Treating this chunk as an independent test would lose necessary prior tree state and future validation coverage.
- The operation rows rely on exact inclusive range endpoints. Off-by-one changes would materially alter node splitting, gap tracking, and entry-count expectations.
- The very large constants require `unsigned long` width; this is why the surrounding tests are gated to 64-bit builds.
- `SNULL` rows exercise NULL range stores, which are easy to confuse with erase semantics but follow different entry-count adjustment logic in the harness.
- `ERASE` rows only execute the erase check when `s_entry` exists at the start probe. Whether an erase is active depends on prior table state, not only the row itself.
- The expected count logic uses Maple Tree internals such as node offsets and loaded range bounds. If internal iterator semantics change, this replay table may expose mismatches even though the table rows are unchanged.

## Unresolved Cross-Chunk References

- The beginning of `set[]`, including its declaration and initial operations, is outside this chunk. Those rows establish the initial tree state before line 6984.
- The continuation of `set[]` after line 13552 is outside this chunk. Later rows consume the tree shape left by this chunk.
- The closing of `set[]`, the call to `check_erase2_testset(mt, set, ARRAY_SIZE(set))`, and subsequent additional regression sets are outside this chunk.
- The helper implementation details for `check_erase2_testset()`, `mas_ce2_over_count()`, and `mas_range_load()` are outside this chunk but are required to interpret the rows operationally.
