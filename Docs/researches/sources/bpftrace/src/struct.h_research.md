# Research: sources/bpftrace/src/struct.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/struct.h`
Purpose: declarations for bitfield metadata, field/struct descriptors, and `StructManager`. Important symbols: `RETVAL_FIELD_NAME`, `Bitfield::to_opaque`, `Field` with `is_data_loc`, `Struct` record metadata (`size`, `align`, `padded`, `allow_override`, `is_tracepoint_args`), and manager interfaces. Dependencies: cereal serialization, AST/types headers, `util/hash.h`, `util/opaque.h`. Integration role: shared type metadata layer used across parser/semantic/codegen components. Risks/study notes: serialization support means these layouts are persisted somewhere in the pipeline; `is_data_loc` encodes tracepoint-specific semantics and must be honored by readers.
