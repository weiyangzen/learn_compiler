# Research: sources/binutils-gdb/gprofng/src/BaseMetric.h

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/BaseMetric.h`
- Purpose: declares the `BaseMetric` abstraction and the `Definition` tree used for derived metrics.
- Important symbols/config:
  - `BaseMetric::Type` and `SubType` enums are explicitly synced with `AnMetric.java`.
  - Accessors expose packet type, value style, precision, expressions, and HWC linkage.
  - `Definition` supports `opPrimitive` and `opDivide`.
  - Precision macros `METRIC_SIG_PRECISION` and `METRIC_HR_PRECISION` both map to `MICROSEC`.
- Dependencies/integration:
  - Includes `dbe_structs.h`, `hwcentry.h`, and `Table.h`.
  - Uses forward declarations for `Expression`, `Definition`, `Histable`, and `Vector`.
- Integration role: shared metric metadata model across report/view code.
- Risks:
  - Header itself documents `last_id` as not MT-safe.
  - Enum ordering is part of an external contract with Java code, so additions/reorders are ABI/API-sensitive.
- Study notes: this header is the schema for what a metric means: source packets, value type, visibility, and optional comparison/derived behavior.
