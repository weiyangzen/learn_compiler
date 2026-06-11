# Research: sources/bpf-next/tools/lib/thermal/commands.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/thermal/commands.c`
Purpose: command-path netlink client for enumerating and querying thermal zones, trips, governors, cdevs, and thresholds, and for threshold mutation commands. Important symbols: `thermal_genl_policy`, per-message parsers like `parse_tz_get()` / `parse_cdev_get()` / `parse_threshold_get()`, `handle_netlink()`, command table `thermal_cmds`, and wrapper APIs `thermal_cmd_get_*`, `thermal_cmd_threshold_*`, `thermal_cmd_init/exit`. Dependencies/integration: built on the internal `thermal_nl` netlink transport and the public `thermal.h` structs; this is the request/response half of libthermal. Risks/study notes: several parsers assume attribute ordering such that IDs arrive before names/data, otherwise they index uninitialized array slots; sentinel termination conventions are `id = -1` for lists and `temperature = INT_MAX` for thresholds.
