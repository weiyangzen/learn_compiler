# Research: sources/babeltrace/src/cpp-common/bt2/component-port.hpp

Source group: `group-000012-b1f593924c86`
Grouped report: `Docs/researches/groups/group-000012-b1f593924c86_research.md`

## `sources/babeltrace/src/cpp-common/bt2/component-port.hpp`
- Purpose: const-side wrappers for components and their input/output ports, including reusable port-container iteration and lookup.
- Important symbols: `ConstComponent`, `ConstSourceComponent`, `ConstFilterComponent`, `ConstSinkComponent`, `ConstComponentPorts<...>`, and `ConstPort<...>`.
- Dependencies: built on `BorrowedObject`, `BorrowedObjectIterator`, `OptionalBorrowedObject`, `SharedObject`, `CStringView`, and the component/port portions of the C API.
- Integration role: used by graph connection (`ConstOutputPort`/`ConstInputPort`), component callbacks, and general introspection of connected graph topology.
- Risks: `operator[](index)` wrappers do not bounds-check. Name lookup correctly returns `OptionalBorrowedObject`, but borrowed semantics still require the parent component to remain alive. Visible code issue: `ConstPortRefFuncs` calls `ConstPortSpec<LibObjT>::port(...)`, while the shown specializations define `asPort(...)`; as shown, that does not line up.
- Study notes: `ConstComponentPortsSpec` is the real dispatch table; all per-component port behavior is routed through those specializations.
