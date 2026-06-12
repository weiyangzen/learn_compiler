# Chunk Research: chunk_4b70ca4bcde5_0003

Source path: `sources/linux/tools/testing/radix-tree/maple.c`
Line range: 13553-20032

## Scope

This chunk is a data-heavy slice of the maple tree erase/range regression tests. It starts in the middle of the local static operation table `set23[]`, contains the complete local static operation table `set24[]`, and contains the opening/middle portion of `set25[]`. These arrays live inside `check_erase2_sets(struct maple_tree *mt)`, a 64-bit erase/range test collection described nearby as tests pulled from KVM tree modifications that previously failed.

The visible operation rows are all triples of:

- `STORE, start, end`
- `SNULL, start, end`
- `ERASE, start, end`

Within this line range there are 4,987 `STORE` rows, 973 `SNULL` rows, and 516 `ERASE` rows. The rows encode replay scripts over large unsigned-long address intervals, many of them page-aligned or near page-aligned, with repeated split, overwrite, null-store, and erase patterns.

## APIs and Data Contracts

The chunk does not define callable functions, exported symbols, structs, or macros. Its API surface is the local static data consumed by the earlier helper:

- `check_erase2_testset(struct maple_tree *mt, const unsigned long *set, unsigned long size)`
- `STORE`, `SNULL`, and `ERASE` integer tags defined earlier in the file
- `ARRAY_SIZE(setN)` at call sites later in `check_erase2_sets()`

The tables depend on the invariant that each logical operation is exactly three `unsigned long` entries: operation tag, inclusive start index, inclusive end index. Any insertion, deletion, or chunk merge error that shifts one value would corrupt all following operations because the runner advances by `i += 3`.

Visible table boundaries:

- Lines 13553-13982: tail of `set23[]`; the start of `set23[]` is before this chunk.
- Lines 13983-15144: complete `set24[]`.
- Lines 15145-20032: beginning/middle of `set25[]`; the remainder of `set25[]` is after this chunk.

Later call sites in the same function run:

- `check_erase2_testset(mt, set24, ARRAY_SIZE(set24))`
- `check_erase2_testset(mt, set25, ARRAY_SIZE(set25))`

## Control Flow

There is no branch or loop syntax in this chunk itself. Runtime control flow is data-driven by the replay harness outside the chunk:

1. `check_erase2_sets()` initializes a maple tree with `MT_FLAGS_ALLOC_RANGE` and a non-kernel allocation mode via `mt_set_non_kernel(...)`.
2. `check_erase2_testset()` iterates the selected operation array in three-value increments.
3. For `STORE`, it stores `xa_mk_value(start)` over `[start, end]`.
4. For `SNULL`, it stores `NULL` over `[start, end]`, exercising null range storage and gap handling.
5. For `ERASE`, it checks and erases a value at the start index.
6. After each operation, the harness validates tree shape and cross-checks iterator counts with `mt_for_each()` and `mas_for_each()`.

The visible row patterns intentionally trigger control-flow paths in the maple tree implementation rather than in this source slice. Common patterns include:

- Store a broad range, split it with `SNULL`, then store the split fragments.
- Store adjacent or nested ranges and erase one side of the split.
- Repeatedly extend one lower bound to increasing upper bounds.
- Alternate address-space-like high ranges with low test ranges such as `4194304`, `7221248`, and `53080064`.

## State Effects

The tables mutate only the runtime state of the `struct maple_tree *mt` passed to the replay harness. They do not own storage and do not persist state outside test execution.

Expected state effects include:

- `STORE` creates or overwrites present maple tree ranges with tagged xarray values derived from the start address.
- `SNULL` creates explicit NULL-covered ranges or removes/neutralizes existing ranges depending on how the current tree spans the operation.
- `ERASE` removes previously stored entries and expects `check_erase()` to verify the value at the start address.
- The harness maintains an `entry_count` shadow model to ensure iterator-visible entries match expected tree content after every operation.

`set24[]` is fully contained and therefore can be evaluated independently by the harness once the earlier definitions are visible. `set23[]` and `set25[]` cannot be fully reasoned about from this chunk alone because this chunk lacks the start of `set23[]` and the end of `set25[]`.

## Dependencies

This chunk depends on earlier definitions and helpers in `maple.c`:

- Operation tag macros `STORE`, `SNULL`, `ERASE`.
- `erase_check_store_range`, which maps table ranges to `mtree_test_store_range()`.
- `check_erase2_testset()`, including its `entry_count` accounting and validation.
- Maple state helpers such as `MA_STATE`, `mas_range_load()`, `mas_next()`, `mas_reset()`, and `mas_for_each()`.
- Maple tree validation and inspection helpers including `mt_validate()`, `mt_height()`, `mtree_load()`, `mt_for_each()`, and `MT_BUG_ON()`.
- XArray value encoding via `xa_mk_value()`.
- RCU synchronization at call sites with `rcu_barrier()` and iterator-side `rcu_read_lock()`.

It also depends on later code in the same function for actual execution, especially the call sites for `set24` and `set25` and the tree teardown/reinitialization sequence around them.

## Risks

- The chunk boundaries split operation tables. Line 13553 starts inside `set23[]`; line 20032 ends inside `set25[]`. Any automated chunk merge must preserve exact ordering across neighboring chunks.
- The data contract is positional. A missing comma, dropped number, or inserted line can desynchronize every later triple.
- These are very large numeric ranges stored as `unsigned long`; the tests are guarded by 64-bit configuration. Porting or analyzing them under 32-bit assumptions would be invalid.
- Many ranges are adjacent by one or separated by page-sized gaps. Off-by-one changes to inclusive end indices would change split/merge behavior.
- `SNULL` rows are semantically distinct from `ERASE` rows even though both can remove visible entries. Collapsing them in analysis would miss explicit NULL-range behavior and gap validation.
- The arrays are regression inputs, not generated at runtime. Their apparent repetition is important because repeated split/overwrite sequences can expose stateful bugs in maple node layout, gap metadata, and iterator retry handling.

## Unresolved Cross-Chunk References

- The start and name context for `set23[]` are outside this chunk. This chunk only sees its trailing operations and closing brace at line 13982.
- `set25[]` continues after line 20032 and is not closed in this chunk. Its final operation count and full replay behavior require the next chunk.
- The enclosing `check_erase2_sets()` function begins before this chunk and ends after it; local variable setup, comments, and the complete sequence of set invocations are cross-chunk context.
- `set24[]` and `set25[]` call sites appear much later in the same file, outside the requested range.
- The replay semantics are defined by helper code near the top of the erase2 section, outside this chunk; this report infers runtime behavior from those visible helper definitions but the chunk itself only provides data.
