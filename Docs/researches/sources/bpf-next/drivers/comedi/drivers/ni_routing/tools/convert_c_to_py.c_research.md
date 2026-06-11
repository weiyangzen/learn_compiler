# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/convert_c_to_py.c

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/convert_c_to_py.c`
- Purpose: compile-time extractor that loads the real C route tables and writes a Python file (`ni_values.py`) containing serializable dictionaries.
- Important symbols:
  - Defines `NI_ROUTE_VALUE_EXTERNAL_CONVERSION 1` before including route tables, enabling richer marker inspection.
  - Includes `../ni_route_values.c`, `../ni_device_routes.c`, and generated `all_cfiles.c` to pull the full dataset into one program.
  - `family_write()` emits `ni_route_values = {...}`.
  - `device_write()` emits `ni_device_routes = {...}`.
  - `MARKED_V/I/U` and `UNMARK()` from the header decode tagged register values.
- Dependencies: generated/real route table translation units, standard C library I/O, NI signal metadata from the included headers.
- Integration role: bridge from compiled C data structures to a Python representation used by downstream CSV exporters.
- Risks:
  - Relies on textual inclusion of multiple `.c` files; duplicate symbol issues are avoided only because this is a standalone converter build.
  - Validity checks are limited to signal-range and marker-bit sanity.
  - Output format is Python source, not JSON; downstream scripts must import it successfully.
- Study notes: the “external conversion” mode exists primarily for this tool so it can preserve `V/I/U` distinctions that would otherwise collapse in kernel builds.
