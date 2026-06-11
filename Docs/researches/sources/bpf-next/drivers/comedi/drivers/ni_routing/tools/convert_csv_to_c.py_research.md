# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/convert_csv_to_c.py

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/convert_csv_to_c.py`
- Purpose: converts editable CSV route tables back into generated C source, extern headers, and makefile fragments.
- Important symbols/functions:
  - `routedict_to_structinit_single()`: builds a `struct family_route_values` initializer.
  - `routedict_to_routelist_single()`: builds a `struct ni_device_routes` initializer.
  - `DeviceRoutes` and `RouteValues`: `CSVCollection` subclasses that load CSV sheets and emit the corresponding generated files.
  - `c_to_o()`: helper for makefile object-list fragments.
- Configuration/behavior:
  - Uses `eval(..., comedi_h.__dict__)` to numerically sort signal names according to UAPI constants.
  - Emits consolidated files plus per-device/per-family files into `c/`.
  - Generates extern headers `ni_device_routes/all.h` and `ni_route_values/all.h`.
- Dependencies: `comedi_h` Python binding, `CSVCollection`, filesystem layout, and CSV sheets under `csv/route_values` and `csv/device_routes`.
- Integration role: this is the main forward generator from spreadsheet-like route definitions to checked-in C tables.
- Risks:
  - `eval()` on CSV-derived signal expressions is powerful and assumes trusted input.
  - `return_name=True` path in `routedict_to_structinit_single()` returns `N`, which is undefined; currently unused but broken.
  - The generator preserves comments only from templates, not arbitrary manual annotations inside existing generated files.
- Study notes: understanding the source/destination transposition logic is key; CSVs are row-major by source, while the generated tables are destination-major.
