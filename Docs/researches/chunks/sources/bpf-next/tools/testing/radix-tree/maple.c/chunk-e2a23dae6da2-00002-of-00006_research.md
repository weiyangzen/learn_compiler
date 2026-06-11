## `sources/bpf-next/tools/testing/radix-tree/maple.c`

This chunk is dominated by static test-vector data for maple tree range operations. It contains large `static const unsigned long setN[]` arrays, with operation triplets such as `STORE, start, end`, `ERASE, start, end`, and `SNULL, start, end`. The visible portion starts mid-array, then defines `set11` through `set23` at least partially.

Important symbols/configuration:
- `set11`-`set23`: ordered operation streams over unsigned-long index ranges.
- `STORE`: appears to insert or assign a range.
- `ERASE`: appears to remove a range.
- `SNULL`: appears to assert or set a null/empty range state; exact semantics are not visible here.
- `set12` includes comments marking contrived cases:
  - single-point store: `STORE, 140014592741375, 140014592741375`
  - “creates first entry retry”
- `set13` includes comments with apparent pointer-like values and one `deleted (257)` marker, suggesting replay of a captured kernel/maple-tree state.
- Later sets combine high virtual-address-like ranges, low numeric ranges such as `4194304`, and repeated widening/narrowing stores, likely stressing range splitting, merging, overwrite, null transitions, and erase behavior.

Dependencies are implicit. The chunk depends on macros or enum constants named `STORE`, `ERASE`, and `SNULL`, and on consumer code elsewhere in `maple.c` that interprets each array as command triples. Those definitions and consumers are not visible in this chunk.

Integration role: these arrays are fixture data for radix-tree/maple-tree testing under `tools/testing/radix-tree`. The visible data is not algorithmic implementation itself; it is replay input for exercising maple-tree range behavior across many edge cases, including adjacent ranges, single-page-sized intervals, large virtual-address ranges, repeated replacement of subranges, and erasure after splitting.

Risks and maintenance concerns:
- The arrays are manually fragile: every command must have exactly three entries, and a missing terminator or truncated range would silently corrupt later parsing if the consumer only walks by stride.
- The chunk begins and ends inside arrays, so correctness of surrounding braces, terminators, and invocation tables cannot be verified from this view.
- Large literal address values make intent hard to audit; comments are sparse except for a few special cases.
- Repeated overlapping stores and erases are likely intentional stress cases, so “deduplicating” or sorting this data would risk destroying test coverage.

Study notes:
- Treat each array as a chronological trace, not a set of final ranges.
- Focus on boundary behavior: exact endpoints, one-element erases, adjacent range splits, and repeated overwrite of the same start address.
- `SNULL` cases are especially important because they appear to force null gaps inside previously stored ranges, then restore or erase adjacent pieces.
- `set12`, `set13`, and the long `SNULL`-heavy `set14`-`set20` sequences are the most useful visible cases for understanding retry, deletion, splitting, and range-hole behavior.
