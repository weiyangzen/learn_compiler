# Research: sources/bpf-next/drivers/regulator/of_regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/of_regulator.c`
- Purpose: generic regulator-framework OF helpers. It parses regulator constraints/init data from DT, matches regulator child nodes to driver-supplied tables, resolves supply links, validates coupling metadata, and supports bulk regulator acquisition.
- Important symbols: `of_get_regulation_constraints()` is the core parser; `of_regulator_match()` handles multi-child matching; `regulator_of_get_init_data()` bridges a `regulator_desc` to its DT node and optional driver parse callback; `of_regulator_dev_lookup()` and `_of_regulator_get()` resolve providers by supply phandles.
- Parsed configuration: min/max voltage/current, current limit, power budget, on/off policy, active discharge, ramp/settling times, initial/allowed modes through `desc->of_map_mode`, protection limits, suspend states, coupled-regulator spread data, and over-current protection enablement.
- Dependencies/integration: tightly coupled to regulator core internals (`internal.h`, `regulator_class`, `_regulator_get_common*`); drivers use these helpers indirectly when registering descriptors with `of_match`, `regulators_node`, and optional `of_parse_cb`.
- Risks: `fill_limit()` treats value `1` as “enable default limit” rather than a literal numeric threshold; matching prefers deprecated `regulator-compatible` over node name; coupling validation is strict about mutual links and equal `max_spread`; `of_regulator_match()` stops on the first parse failure and clears all partial matches.
- Study notes: this file explains how driver descriptors and DT schemas interact. If a driver sets `of_map_mode`, `regulators_node`, or `of_parse_cb`, the behavior here is what makes those fields matter.
