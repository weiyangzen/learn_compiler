# Research: sources/bpf-next/drivers/comedi/drivers/ni_routes.c

Source group: `group-001207-e51b8cc7ab2d`
Grouped report: `Docs/researches/groups/group-001207-e51b8cc7ab2d_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routes.c`
- Routing helper module that maps NI global signal names to hardware selector values and board-valid route sets. It is the source of the high-level routing used by the NI MIO driver’s RTSI/PFI/global route APIs.
- Important symbols/config:
  `ni_assign_device_routes()` binds two independent tables into `ni_route_tables`: per-family route-value matrix and per-board valid-route list.
  `ni_get_valid_routes()` and `ni_count_valid_routes()` implement route enumeration for `INSN_DEVICE_CONFIG_GET_ROUTES`.
  `ni_is_cmd_dest()` marks destinations that are only configurable indirectly through `comedi_cmd` trigger arguments.
- Lookup/search mechanics:
  `ni_sort_device_routes()` sorts destination route sets and per-destination source lists at module init.
  `ni_find_route_set()` and `ni_route_set_has_source()` use `bsearch()` over those sorted arrays.
  `ni_lookup_route_register()` converts a raw `(src,dest)` pair into a selector without checking board validity.
  `ni_route_to_register()` validates against board routes and also encodes indirect RTSI cases: direct selector, `RGOUT0` selector, or `BIT(6)` to mean “requires RTSI_BRD mux”.
  `ni_find_route_source()` reverses a selector back into a global source name.
- Dependencies visible here: generated/static routing data from `ni_routing/ni_route_values.h` and `ni_routing/ni_device_routes.h`, plus channel classification macros from the NI routing headers.
- Risks/study notes:
  tables are sentinel-terminated and depend on `module_init()` sorting before lookups;
  route assignment can fail partially, leaving only one of the tables populated;
  indirect RTSI semantics are nontrivial and are relied on explicitly by `ni_mio_common.c`’s `connect_route()` / `disconnect_route()` logic.
