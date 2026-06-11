# Research: sources/bpf-next/include/linux/node.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/node.h`
- Purpose: NUMA node device/topology representation and node performance/cache metadata API.
- Key symbols: `access_coordinate`, `node_cache_attrs`, `node`, node hotplug notification APIs, register/unregister helpers, `to_node()`.
- Dependencies/integration: used by driver core/system device code and NUMA/hmem reporting.
- Risks/study notes: most topology/perf reporting becomes stubs without relevant configs; hotplug notifier semantics are part of node lifecycle.
