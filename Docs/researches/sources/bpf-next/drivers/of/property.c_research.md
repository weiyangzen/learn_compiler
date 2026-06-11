# Research: sources/bpf-next/drivers/of/property.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/property.c`
- Purpose: broad property/graph access layer plus OF-backed `fwnode_operations` and supplier-link discovery for fw_devlink.
- Important symbols/config: scalar/array readers (`of_property_read_*`), string helpers, graph walkers (`of_graph_*`), `of_fwnode_ops`, supplier parsers in `of_supplier_bindings[]`, `of_fwnode_add_links()`.
- Dependencies/integration: fronts most common OF property parsing for the rest of the kernel; bridges OF nodes into generic firmware-node consumers; creates supplier links for clocks, power domains, GPIOs, interrupts, graph endpoints, regulators, etc.
- Risks/study notes: boolean-property reads warn if a value exists; array readers uniformly validate size via `of_find_property_value_of_size()`; supplier-link creation is heuristic and property-name driven, so optional-vs-mandatory behavior depends on `fw_devlink_is_strict()` and per-binding flags.
