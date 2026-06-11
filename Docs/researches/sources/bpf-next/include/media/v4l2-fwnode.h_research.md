# Research: sources/bpf-next/include/media/v4l2-fwnode.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-fwnode.h`
- Purpose/integration: firmware-node parsing library for media endpoints, bus descriptions, connectors, graph links, and device properties. It is the V4L2-facing parser for DT/ACPI graph topology and per-device metadata.
- Key symbols/deps: `v4l2_fwnode_endpoint` stores parsed bus config plus optional `link_frequencies`; `v4l2_fwnode_link` captures local/remote endpoint ownership; `v4l2_fwnode_connector` models analog/composite/svideo connectors and connector-to-device links. Depends on `fwnode.h`, lists, types, and `v4l2-mediabus.h`.
- Risks/study notes: bus-type guessing is explicitly deprecated; new code should provide/expect explicit `bus-type`. `..._alloc_parse()` allocates variable-sized data that must be released with `v4l2_fwnode_endpoint_free()`, and link parsing acquires fwnode references that must be dropped with `v4l2_fwnode_put_link()`.
