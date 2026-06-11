# Research: sources/babeltrace/include/babeltrace2/integer-range-set.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/integer-range-set.h`
- Purpose: public ABI for unordered sets of inclusive signed/unsigned 64-bit integer ranges.
- Important symbols: opaque range types `bt_integer_range_unsigned`/`_signed`; abstract `bt_integer_range_set`; concrete `bt_integer_range_set_unsigned`/`_signed`; range getters and equality tests; set creation, add-range, borrow-by-index, set equality, abstract upcasts, and refcount helpers/macros.
- Dependencies: `stdint.h`, `stddef.h`, and `babeltrace2/types.h`.
- Integration role: shared utility container used by other APIs, explicitly including MIP version restriction in `graph/message.h`.
- Risks: sets are not normalized automatically, overlapping ranges are allowed, and there is no removal API. Equality is exact set-of-ranges equality, not “same numeric union” equality. Borrowed range pointers become invalid after set mutation.
- Study notes: documentation on `*_get_lower()`/`*_get_upper()` uses `@bt_pre_is_bool_val`, which looks like a doc copy/paste mistake rather than a real semantic precondition. Also, index-based access exposes storage order even though the set is described as unordered, so consumers should not depend on ordering.
