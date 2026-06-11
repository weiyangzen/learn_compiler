# Research: sources/bpf-next/tools/perf/util/maps.h

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/maps.h`
- Purpose: public API for map collections and kernel-map metadata.
- Important symbols/config:
  - `struct kmap` adds kernel-only metadata: relocation symbol, owning `maps`, and display name.
  - Exposes lifecycle, lookup, insertion/removal, overlap repair, merge, and iteration helpers for `struct maps`.
  - `KMAP_NAME_LEN` defines fixed storage for extra-kernel map naming.
- Dependencies: map/machine forward declarations and optional unwind types.
- Integration role: surface area used by `machine.c` and many resolvers to manage address spaces.
- Risks: callers must honor reference-counted ownership on returned maps and `maps` objects.
- Study notes: pair with `map.h`; `maps` is the collection, `map` is the element.
