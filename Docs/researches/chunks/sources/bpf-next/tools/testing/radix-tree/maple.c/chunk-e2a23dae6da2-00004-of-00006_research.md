## `sources/bpf-next/tools/testing/radix-tree/maple.c`

**Purpose:** This chunk is almost entirely static test-vector data for `maple.c`. It defines large `static const unsigned long` arrays containing operation streams over inclusive numeric ranges. The visible operation tokens are `STORE`, `ERASE`, and `SNULL`, each followed by two unsigned long bounds. The file appears to use these arrays as replay inputs for maple/radix-tree range behavior tests.

**Important symbols/configuration:**
- Visible arrays include the tail of a previous set, then `set26`, `set27`, `set28`, `set29`, `set30`, `set31`, `set32`, `set33`, and the beginning of `set34`.
- Each array stores triplets: operation token, start index/address, end index/address.
- `STORE` dominates the sequences and appears to insert or cover ranges.
- `ERASE` removes previously stored ranges or subranges.
- `SNULL` marks a distinct operation/checkpoint involving a range; its exact semantics are not defined in this chunk.
- Constants are large `unsigned long` values, many resembling canonical userspace virtual addresses plus some low addresses such as `4194304`, `33853440`, and similar.

**Dependencies:** The chunk depends on definitions for `STORE`, `ERASE`, and `SNULL`, plus whatever replay harness consumes these `unsigned long` arrays. No includes, functions, structs, macros, or build configuration are visible here. Because the arrays use large values, the tests implicitly depend on `unsigned long` being wide enough for the supplied ranges.

**Integration role:** These arrays are likely fixtures for a data-driven test runner elsewhere in `maple.c`. The operation streams exercise repeated range splitting, merging, overwriting, null-handling, and erasure across many address-like intervals. Later sets, especially `set29` through `set34`, contain broad hierarchical range subdivision patterns followed by many erase operations, making them useful for stressing tree rebalancing and boundary handling.

**Risks:**
- The visible chunk starts and ends inside array data, so the surrounding declarations, dispatch table, and validation logic are unavailable.
- The format is fragile: a missing comma, terminator, or operation token would corrupt all subsequent triplet parsing.
- The very large constants may fail or truncate on 32-bit `unsigned long` platforms.
- The arrays look generated or captured; manual review for semantic correctness is difficult.
- Repeated adjacent ranges such as `x..x+4095`, `x+4096..y`, and erase/re-store loops make off-by-one bugs especially important.

**Study notes:**
- Treat each set as a replay script, not algorithmic code.
- Pay attention to inclusive range boundaries: many operations split exactly at `4095`, `8191`, `16383`, `32767`, or larger power-of-two aligned offsets.
- The dense erase blocks in `set29` through `set32` are likely the highest-value parts for studying deletion behavior.
- `set34` is truncated in this chunk, so do not assume its initializer or operation sequence is complete from this view alone.
