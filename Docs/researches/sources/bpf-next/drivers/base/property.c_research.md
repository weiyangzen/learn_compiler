# Research: sources/bpf-next/drivers/base/property.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/property.c`
- Purpose: unified firmware-node property API spanning OF and generic `fwnode`, plus graph/connection helpers and a few device capability queries.
- Important symbols: base fwnode selection `__dev_fwnode()` / const variant; property presence/read helpers for bool, integer arrays, strings, match helpers, and reference args; hierarchy iteration helpers `fwnode_get_parent()`, child iterators, parent counters; graph APIs `fwnode_graph_get_next_endpoint()`, remote endpoint/port/parent, parse/count/find-by-id; connection matching `fwnode_connection_find_match(es)`; misc helpers `device_dma_supported()`, `device_get_dma_attr()`, `fwnode_get_phy_mode()`, `fwnode_iomap()`, `fwnode_irq_get(_byname)`, `device_get_match_data()`.
- Dependencies: `struct fwnode_handle` ops tables, OF bridge via `of_fwnode_handle()`, PHY interface mode table, graph/reference semantics supplied by backend firmware providers.
- Integration role: abstraction layer letting drivers consume firmware properties without hard-coding Device Tree vs ACPI vs software-node behavior; many helpers consult `fwnode->secondary` as fallback.
- Risks: semantics vary by backend op availability; some helpers return `-EINVAL`, others `-ENOENT`/`-ENXIO` depending on missing node vs unsupported op; graph iteration/reference APIs require careful `fwnode_handle_put()` discipline.
- Study notes: fallback to `secondary` is a recurring pattern for property lookup and child enumeration; `fwnode_graph_get_endpoint_by_id()` filters out disabled/unconnected remotes unless flagged otherwise.
