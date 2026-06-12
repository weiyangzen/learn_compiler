# Chunk Research: chunk_8c3711428e9b_0005

Source path: `sources/linux/tools/testing/radix-tree/maple.c`
Line range: 26508-33630

## Scope

This chunk is a middle slice of the 64-bit `check_erase2_sets()` maple tree regression corpus. It contains:

- The tail of `set34[]`, beginning mid-array at line 26508 and closing at line 26809.
- Complete local operation arrays `set35[]` through `set43[]` at lines 26810-33493.
- Local test state declarations and the beginning of the replay sequence for earlier arrays `set[]` through `set17[]` at lines 33495-33630.

The arrays are not generic data tables; they are ordered operation traces consumed by `check_erase2_testset()`. Each logical operation is encoded as a 3-word tuple:

- `STORE, start, end`: store `xa_mk_value(start)` over an inclusive range.
- `SNULL, start, end`: store `NULL` over an inclusive range.
- `ERASE, start, end`: erase at `start` and expect the erased value to match the stored `xa_mk_value(start)`.

The requested range is boundary-fragmented: it starts after `set34[]` has already begun, and it ends in the middle of the comment that introduces `set18` replay behavior.

## APIs And Test Surface

This chunk does not define externally callable APIs. Its visible program surface is static test data plus calls into maple tree test helpers.

Visible local data:

- `set34[]` tail: a large high-address trace ending in many paired `ERASE` operations. The opening declaration and early operations are before this chunk.
- `set35[]` and `set36[]`: large traces that repeatedly split, null, restore, and erase adjacent virtual-memory-like ranges. They include many 4 KiB-aligned low-end subranges, larger merged ranges, and later cleanup erases. These traces are later associated with empty-leaf-at-parent-end gap regressions outside the chunk.
- `set37[]` and `set38[]`: similar range-splitting traces with explicit post-replay load checks in the following chunk. `set37[]` is shorter and `set38[]` expands into a much larger descending/fragmenting address corpus.
- `set39[]` and `set40[]`: additional high-address traces with dense `STORE`/`SNULL`/`ERASE` patterns over adjacent and nested ranges.
- `set41[]`: a trace that first builds range-split virtual-address state, then inserts a long run of small 4 KiB-like ranges at regular offsets, and finally nulls a broad span after splitting the first of those small ranges.
- `set42[]`: a large 32-bit-address-space trace. It begins with broad `STORE` ranges, then repeatedly drills into, nulls, restores, and splits gaps. Its embedded comment records an `mmap` top-down gap-search failure involving `mas.index == 4041162752`, `mas.last == 4041191423`, and a requested size of 28672.
- `set43[]`: a short trace used for a later gap-calculation off-by-one check. It mixes a high stack-like range, a low `4194304..6443007` range, a `206158430208..206160674815` range, and a couple of high mappings.
- Local variables at lines 33495-33499: `count`, unused-in-this-chunk `ptr`, and `MA_STATE(mas, mt, 0, 0)`.

Visible helper/API calls:

- `mt_set_non_kernel(n)` changes the test harness allocation/failure mode or non-kernel behavior before selected replays.
- `mt_init_flags(mt, flags)` initializes the tree, most often with `MT_FLAGS_ALLOC_RANGE` for range-aware allocation/gap testing.
- `check_erase2_testset(mt, setN, ARRAY_SIZE(setN))` replays a tuple array and validates tree consistency after each tuple.
- `mtree_destroy(mt)` tears down each tree instance after a scenario.
- `rcu_read_lock()`, `rcu_read_unlock()`, and `rcu_barrier()` bracket or flush RCU-visible maple state after iteration/replay.
- `mas_for_each(&mas, entry, ULONG_MAX)` iterates tree entries through a maple state.
- `mas_reset(&mas)`, direct `mas.tree`/`mas.index` assignment, and `mas_empty_area_rev()` exercise reverse empty-area lookup state.
- `mtree_erase()`, `mt_find()`, `mtree_load()`, `MT_BUG_ON()`, and `BUG_ON()` provide targeted assertions around replay side effects.

## Control Flow

Most of the chunk is declarative array content. Runtime control flow begins at line 33495 inside `check_erase2_sets()`:

1. A reusable `ma_state` is declared for `mt`.
2. Earlier arrays `set[]`, `set2[]`, `set3[]`, and `set4[]` are replayed under different tree flags and `mt_set_non_kernel()` settings. These array definitions are outside the chunk.
3. `set4[]` is followed by an RCU read-side `mas_for_each()` scan that ignores `xa_is_zero(entry)`, then an RCU barrier and tree destruction.
4. `set5[]` through `set10[]` are replayed with `MT_FLAGS_ALLOC_RANGE`, with RCU barriers and fresh tree destruction between scenarios.
5. `set11[]` is replayed, then `mas_empty_area_rev(&mas, 12288, 140014592737280, 0x2000)` must produce `mas.last == 140014592573439`.
6. `set12[]` is replayed, then a full `mas_for_each()` iteration counts non-zero entries and fails if more than 13 are observed (`BUG_ON(count > 12)` before increment).
7. `set13[]` is replayed, a specific index is erased with `mtree_erase()`, and reverse empty-area search is called under RCU read lock.
8. `set14[]` and `set15[]` are replayed with standard validation/barrier/destruction sequencing.
9. `set16[]` is documented as a slot-0 limit update regression. After replay, reverse empty-area search must leave `mas.last == 139921865547775`.
10. `set17[]` is documented as a backward-walk bug involving nulls at the end. After replay, reverse empty-area search must leave `mas.last == 139953197322239`; a stricter `mas.index` assertion remains commented out.
11. The chunk ends while introducing `set18[]` replay: only the first two lines of the explanatory comment are present.

The definitions of `set35[]` through `set43[]` are visible here, but their actual replays are not in the requested range. They are therefore data dependencies for later control flow.

## State And Data Effects

The operation arrays encode precise maple tree state transitions:

- `STORE` inserts or overwrites inclusive ranges with an xarray value derived from the range start. This deliberately makes value identity track the start address used by validation.
- `SNULL` creates explicit null ranges, which are distinct from simply having no entry in many of these regression scenarios because null slots affect gap metadata and iterator behavior.
- `ERASE` removes previously stored entries and forces the helper to validate both returned values and structural accounting.

The replay block repeatedly resets tree state by destroying and reinitializing `mt`. It also mutates:

- The maple tree's allocation-range mode via `MT_FLAGS_ALLOC_RANGE`.
- Global or harness-level non-kernel behavior through `mt_set_non_kernel()`, with values such as `2`, `3`, `99`, and `100`.
- The reusable `mas` fields through `mas_reset()`, `mas.tree = mt`, `mas.index = 0`, `mas_empty_area_rev()`, and `mas_for_each()`.
- RCU-visible deferred state via `rcu_barrier()` after many replays.

The visible postconditions focus on gap metadata and iterator correctness rather than just key/value presence. Examples include exact `mas.last` values after reverse empty-area searches, absence of a found entry after `mt_find()` for a specific range, and bounded iteration counts after `set12[]`.

## Dependencies

This chunk depends on definitions and helpers outside the line range:

- The start of `check_erase2_sets()`, including `entry`, `start`, and arrays `set[]` through most of `set34[]`, is before line 26508.
- Tuple opcode macros `STORE`, `SNULL`, and `ERASE`, plus `check_erase2_testset()`, are defined earlier in the file.
- `check_erase2_testset()` depends on `mas_range_load()`, `mas_ce2_over_count()`, `erase_check_store_range()`, `check_erase()`, `mt_validate()`, `mt_for_each()`, `mas_for_each()`, `mtree_load()`, and `xa_mk_value()` to replay and verify every tuple.
- Maple tree core APIs and test harness macros come from the surrounding radix-tree/maple test environment: `struct maple_tree`, `struct ma_state`, `MA_STATE`, `MT_BUG_ON`, `BUG_ON`, `ARRAY_SIZE`, `ULONG_MAX`, `MT_FLAGS_ALLOC_RANGE`, and RCU helpers.
- The execution of `set34[]` through `set43[]` is after this chunk, so this range alone cannot show the assertions that give each late array its regression meaning.

## Risks And Edge Cases

- Boundary risk: line 26508 begins inside `set34[]`, so the report cannot reconstruct that trace's full setup from this chunk alone.
- Boundary risk: line 33630 ends before the `set18` comment and replay finish, so the reverse-walk max/parent-slot regression is only partially visible here.
- The arrays are highly order-sensitive. Reordering equivalent-looking `STORE`, `SNULL`, and `ERASE` triples would change split/merge history, gap metadata, node fullness, and retry behavior.
- Ranges are inclusive. Off-by-one mistakes at `end` values are central to these tests, especially around 4 KiB boundaries, adjacent splits, and null-at-end cases.
- Explicit null storage is semantically important. Treating `SNULL` as an erase would lose coverage for gaps that are represented through null entries or empty slots after splitting.
- The helper validates entry counts after every operation. Any manual adjustment to tuple sequences risks desynchronizing expected `entry_count` logic in `check_erase2_testset()`.
- `mt_set_non_kernel()` state must be reset to `0` after scenarios. Several visible scenarios do this explicitly; missing resets would leak harness mode into later tests.
- RCU barriers are part of the test contract. Removing or moving them may expose deferred-free or stale-node behavior differently from the intended regression coverage.
- Large decimal constants mix canonical high virtual addresses, lower process-like addresses, and 32-bit-style address ranges. They should not be normalized, truncated, or converted without preserving unsigned long semantics.

## Unresolved Cross-Chunk References

- Previous chunk: the declaration and first operations of `set34[]`, plus arrays `set[]` through `set33[]` that are replayed in the visible control-flow block.
- Previous chunk: the opening of `check_erase2_sets()` and local declarations for `entry` and `start`.
- Previous chunk: opcode macro definitions and the full `check_erase2_testset()` implementation that gives the arrays their semantics.
- Next chunk: the rest of the `set18` comment and replay, plus the rest of the replay sequence for `set19[]` through `set43[]`.
- Next chunk: the explicit postconditions for the arrays defined here, including empty-leaf gap checks for `set35[]`/`set36[]`, specific `mtree_load()` checks for `set37[]`/`set38[]`, the move-gap failure check for `set42[]`, and the gap off-by-one check for `set43[]`.
- Later file: RCU stress tests begin after the end of `check_erase2_sets()` and are separate from this erase/gap corpus.
