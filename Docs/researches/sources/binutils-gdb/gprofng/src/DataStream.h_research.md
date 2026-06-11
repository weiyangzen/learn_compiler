# Research: sources/binutils-gdb/gprofng/src/DataStream.h

Source group: `group-000464-3365febaddf6`
Grouped report: `Docs/researches/groups/group-000464-3365febaddf6_research.md`

## `sources/binutils-gdb/gprofng/src/DataStream.h`
- Purpose: declares the sequential file reader wrapper.
- Important symbols: `set_span()`, raw `read()`, and templated typed `read()` that performs byte swapping when needed.
- Dependencies: directly builds on `Data_window`.
- Integration role: used by binary parsers that need a simple “read next record” API on top of the lower-level window abstraction.
- Risks: caller must inspect returned byte counts; partial reads of typed values are possible and only exact-size reads trigger byte swapping.
- Study notes: `span_offset`, `span_size`, and `span_fileoffset` are the entire stream state, so seeking is only supported indirectly via `set_span()`.
