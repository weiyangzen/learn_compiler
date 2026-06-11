# Research: sources/babeltrace/src/cpp-common/bt2/graph.hpp

Source group: `group-000012-b1f593924c86`
Grouped report: `Docs/researches/groups/group-000012-b1f593924c86_research.md`

## `sources/babeltrace/src/cpp-common/bt2/graph.hpp`
- Purpose: RAII-style wrapper for creating and running a libbabeltrace2 graph, adding components, and connecting ports.
- Important symbols: `Graph::create(mipVersion)`, overloaded `addComponent(...)` for source/filter/sink classes and for `UserComponentT`, `connectPorts()`, `runOnce()`, `run()`, and the private `_addComponent(...)` helper.
- Dependencies: uses the component-class wrappers, component-class developer API (`createComponentClass<UserComponentT>()`), component-port wrappers, value wrappers, and exceptions.
- Integration role: this is the execution/orchestration layer that ties together component classes, init data, params, logging levels, and runtime graph stepping.
- Risks: the forwarding overloads take `InitDataT&& initData` and pass `&initData` through to the C API; this assumes initialization consumes the pointed-to object synchronously and does not retain it. Returned component wrappers are borrowed from the graph, so lifetime follows the graph unless reffed. Status handling is narrow and assumes only the documented error classes appear.
- Study notes: the high-level path for user-defined components is `Graph::addComponent<UserComponentT>()` -> `createComponentClass<UserComponentT>()` -> C graph add API.
