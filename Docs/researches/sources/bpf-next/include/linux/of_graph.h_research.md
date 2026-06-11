# Research: sources/bpf-next/include/linux/of_graph.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_graph.h`
- Parser helpers for graph-style DT bindings (`ports`/`port`/`endpoint`). Common in media/display/interconnect descriptions.
- Important symbols/config: `struct of_endpoint`, iterator macros for endpoints/ports, and helpers like `of_graph_parse_endpoint()`, `of_graph_get_remote_endpoint()`, `of_graph_get_remote_port_parent()`, and `of_graph_get_remote_node()`. Real code needs `CONFIG_OF`.
- Dependencies/integration: built on `device_node` traversal and cleanup attributes from `of.h`; used by subsystems that model links rather than parent/child buses.
- Risks/study notes: iterator comments explicitly call out reference ownership when loops break early. Port/endpoint identity comes from `reg` properties, so malformed DT can produce topology lookup failures without compile-time detection.
