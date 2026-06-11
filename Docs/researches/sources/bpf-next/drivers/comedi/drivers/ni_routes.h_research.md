# Research: sources/bpf-next/drivers/comedi/drivers/ni_routes.h

Source group: `group-001208-4dbfac92d83a`
Grouped report: `Docs/researches/groups/group-001208-4dbfac92d83a_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routes.h`
Defines the routing data model and lookup/validation API used by NI Comedi drivers. Core types are `struct ni_route_set` (one destination, many allowed sources), `struct ni_device_routes` (all route sets for one board), and `struct ni_route_tables` (board-specific valid routes plus family-wide register encoding table).

Important symbols:
- Assignment/lookup: `ni_assign_device_routes()`, `ni_find_route_set()`, `ni_lookup_route_register()`, `ni_find_route_source()`
- Validation/helpers: `ni_route_to_register()`, `route_is_valid()`, `route_register_is_valid()`, `ni_check_trigger_arg*()`
- Classification helpers: `channel_is_pfi()`, `channel_is_rtsi()`, `channel_is_ctr()`, `ni_is_cmd_dest()`
- Export/introspection: `ni_count_valid_routes()`, `ni_get_valid_routes()`, `ni_sort_device_routes()`

Dependencies are Linux kernel headers plus `linux/comedi.h` for NI signal macros like `NI_PFI()`, `TRIGGER_LINE()`, `NI_CtrSource()`. Integration role is as the contract between generated per-board route tables and runtime routing/trigger validation code. Risks: the API mixes abstract NI signal IDs and raw register values (`ni_get_reg_value_roffs()`), so callers must pass the right namespace; generated tables visibly use sentinel-terminated arrays while the struct also has `n_src`, so initialization/postprocessing correctness matters. Study note: BIT(6) is overloaded to mean “requires RTSI mux/intermediate path”, which is important when tracing register semantics.
