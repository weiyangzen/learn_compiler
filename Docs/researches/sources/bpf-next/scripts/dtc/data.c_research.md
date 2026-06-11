# Research: sources/bpf-next/scripts/dtc/data.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/data.c`
- Purpose: low-level mutable blob utilities for dtc property payloads, including allocation growth, concatenation, marker tracking, alignment, and typed appends.
- Important symbols/config: `struct data` carries `len`, `val`, and marker list; `data_grow_for()`, `data_merge()`, `data_insert_at_marker()`, and `data_insert_data()` are central mutation helpers; `alloc_marker()` creates offset-tagged annotations.
- Dependencies/integration: used throughout dtc parsing/fixup/output paths; depends on helpers/macros from `dtc.h` such as `cpu_to_fdt*`, `ALIGN`, `xmalloc/xrealloc`, and marker iteration.
- Risks: `data_grow_for()` doubles from `xlen`, not current capacity, so it relies on callers passing structures whose backing allocation is effectively tracked elsewhere; marker offsets must stay synchronized during insert/merge operations.
- Study notes: markers preserve semantic metadata such as phandle references, strings, and labels through blob edits.
