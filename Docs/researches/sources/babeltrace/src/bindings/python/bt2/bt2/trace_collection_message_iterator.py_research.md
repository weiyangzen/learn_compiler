# Research: sources/babeltrace/src/bindings/python/bt2/bt2/trace_collection_message_iterator.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/trace_collection_message_iterator.py`
- Purpose: orchestrates a whole graph for multi-source trace collection, optional auto-discovery, optional stream-intersection trimming, optional user filter chain, and a proxy sink that feeds a Python iterator.
- Important symbols: `ComponentSpec`, `AutoSourceComponentSpec`, `source_component_specs_from_auto_source_component_specs()`, `_TraceCollectionMessageIteratorProxySink`, and `TraceCollectionMessageIterator`.
- Dependencies/integration: uses plugins, graphs, query executors, component descriptors, message iterators, and MIP negotiation. `_build_graph()` computes the greatest operative MIP, creates a muxer/trimmer chain from the `"utils"` plugin, instantiates source/filter components, auto-connects source output ports, and ends with a sink component that stores one consumed message in a shared list.
- Risks/study notes: stream intersection depends on a query object named `"babeltrace.trace-infos"` and on specific `"utils"` plugin classes (`muxer`, `trimmer`). Port auto-connection uses weakrefs to avoid GC cycles. This file is the best place to study high-level composition of the lower-level graph/component APIs.
