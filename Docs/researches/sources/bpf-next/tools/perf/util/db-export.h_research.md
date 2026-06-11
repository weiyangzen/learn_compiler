# Research: sources/bpf-next/tools/perf/util/db-export.h

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/db-export.h`
- Purpose: interface for database exporters and the normalized `export_sample` payload.
- Important symbols/config:
  - `struct export_sample` carries original event/sample pointers plus resolved DB IDs for comm/DSO/symbol/call-path and optional address-side resolution.
  - `struct db_export` is a callback vtable plus ID counters and optional call-return/call-path processors.
  - Declares helper functions for exporting each object category and context switches.
- Dependencies: forward declarations for perf core structs, Linux lists/types.
- Integration role: stable handoff point between perf analysis code and concrete DB backends.
- Risks:
  - Callback implementations must honor the lifetime assumptions of referenced perf objects; this header passes pointers, not copies.
- Study notes:
  - The ID counters live inside the exporter object, so each exporter instance owns its namespace.
