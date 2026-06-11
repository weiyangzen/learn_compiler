# Research: sources/binutils-gdb/gprofng/src/hist.h

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/hist.h`
Declares the histogram record struct and the small public API around histogram ingestion and assignment. `histogram` stores `[lowpc, highpc)`, `num_bins`, and an in-memory `int *sample` array even though file storage is 16-bit, which is relevant for accumulation semantics. This header is the contract between the gmon parser and the histogram/sample-attribution stage; the key study note is that on-disk versus in-memory sample widths intentionally differ.
