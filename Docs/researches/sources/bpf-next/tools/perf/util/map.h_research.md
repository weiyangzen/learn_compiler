# Research: sources/bpf-next/tools/perf/util/map.h

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/map.h`
- Purpose: public map API plus lightweight inline address-conversion and property helpers.
- Important symbols/config:
  - `enum mapping_type` distinguishes DSO-relative and identity mappings.
  - `DECLARE_RC_STRUCT(map)` shows persisted fields: start/end/pgoff/reloc, DSO pointer, refcount, prot/flags, status bits.
  - Inline helpers for start/end/pgoff/reloc, `map__map_ip()` / `map__unmap_ip()`, setters, and classification.
  - Macros for iterating symbols by name.
- Dependencies: refcounting, rc-check helpers, DSO/symbol/thread forward declarations.
- Integration role: defines the primitive abstraction used by `maps`, `machine`, callchain, and annotation code.
- Risks: callers must respect reference counting and mapping semantics; confusing `map__map_ip()` with `map__unmap_ip()` is an easy bug class.
- Study notes: `map__dso_map_ip()` vs `map__rip_2objdump()` is the key distinction: one is pure map math, the other adapts to object-file conventions.
