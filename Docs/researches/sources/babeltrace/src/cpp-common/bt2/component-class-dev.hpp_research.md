# Research: sources/babeltrace/src/cpp-common/bt2/component-class-dev.hpp

Source group: `group-000012-b1f593924c86`
Grouped report: `Docs/researches/groups/group-000012-b1f593924c86_research.md`

## `sources/babeltrace/src/cpp-common/bt2/component-class-dev.hpp`
- Purpose: CRTP-based developer API for defining C++ source/filter/sink component classes and message iterators, then registering them as libbabeltrace2 component classes.
- Important symbols: `UserComponent` provides `_mLogger`, `_selfComp()`, `_createTraceClass()`, `_createClockClass()`, and metadata defaults `description`/`help`. `UserSourceComponent`, `UserFilterComponent`, and `UserSinkComponent` define default hook surface for `_query`, `_getSupportedMipVersions`, port-connected callbacks, sink `consume()`, and port helpers. `UserMessageIterator` wraps iterator hooks plus message factory helpers and seek support.
- Dependencies: depends directly on the C++ wrapper layer (`component-class.hpp`, `self-component-port.hpp`, `private-query-executor.hpp`, `exc.hpp`) plus bridge glue in `internal/comp-cls-bridge.hpp`; uses `fmt` for log tags and `glib` for `G_UNLIKELY`.
- Integration role: this is the main adapter from user-authored C++ components to the C ABI. `internal::create{Source,Filter,Sink}CompCls()` creates the underlying C component/message-iterator classes, installs bridge callbacks, and `createComponentClass<UserComponentT>()` returns wrapper objects consumable by `Graph`.
- Risks: contracts are mostly implicit and template-based, so missing required members on `UserComponentT` or iterator types fail late and noisily at compile time. `UserMessageIterator::next()` intentionally delays throwing if messages were already produced, which preserves downstream delivery but complicates error timing and thread-error ownership. Visible type issue: `UserFilterComponent::_addInputPort(const CStringView, DataT&)` returns `_OutputPorts::Port` instead of `_InputPorts::Port`.
- Study notes: read the file in two passes: first the user-facing CRTP hooks, then the `internal` bridge creation helpers. The most nontrivial runtime behavior is the delayed-error path in `UserMessageIterator::next()`.
