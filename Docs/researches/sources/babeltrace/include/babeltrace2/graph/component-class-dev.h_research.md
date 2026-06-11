# Research: sources/babeltrace/include/babeltrace2/graph/component-class-dev.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2/graph/component-class-dev.h`
Purpose: modern component-class creation/development API, with exhaustive documentation for lifecycle hooks and typed method signatures. Important symbols: status enums and typedefs for consume/finalize/get-supported-MIP/graph-configured/initialize/port-connected/query methods; creation functions for source/filter/sink classes; property setters for description/help; many method setter functions; mutable upcast helpers. Dependencies: `types.h`, `logging.h`, internal status macros, and many opaque types from the wider graph/value/query/message-iterator API. Integration role: this is the programmable plugin/component authoring surface for building source, filter, and sink component classes in-process. Risks/study notes: lifecycle constraints are dense and semantically important, especially around when ports or iterators may be created and around avoiding refcount cycles on self objects.
