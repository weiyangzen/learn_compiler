# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values.c

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values.c`
- Purpose: central registry of per-family route-value tables.
- Important symbols: `ni_all_route_values[]` contains `&ni_660x_route_values`, `&ni_eseries_route_values`, `&ni_mseries_route_values`, followed by `NULL`.
- Dependencies: `ni_route_values.h` for `struct family_route_values`; `ni_route_values/all.h` for extern declarations.
- Integration role: consumers can iterate this array to find register encodings for a hardware family; the tools also rely on it when exporting data.
- Risks: omission or wrong ordering of a family table would silently hide data from generators or runtime lookup; `NULL` terminator is required for iteration.
- Study notes: this file is only an index layer; the substance lives in the family-specific `.c` files.
