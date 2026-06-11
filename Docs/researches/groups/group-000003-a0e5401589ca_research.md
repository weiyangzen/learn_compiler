## `sources/babeltrace/include/babeltrace2/graph/message.h`
- Purpose: defines the core message ABI for Babeltrace graphs and, via extensive Doxygen, the Message Interchange Protocol (MIP): message kinds, sequencing rules, clock monotonicity, and MIP version negotiation.
- Important symbols: opaque `bt_message`; `bt_message_type` bitflag enum for 8 message kinds; per-kind create/borrow/set APIs; `bt_message_stream_clock_snapshot_state`; refcount helpers `bt_message_get_ref()`, `bt_message_put_ref()`, `BT_MESSAGE_*`; MIP APIs `bt_get_greatest_operative_mip_version*()` and `bt_get_maximal_mip_version()`.
- Dependencies: `babeltrace2/types.h`; cross-references many other ABI types such as `bt_self_message_iterator`, `bt_stream`, `bt_packet`, `bt_event_class`, `bt_clock_snapshot`, `bt_component_descriptor_set`, `bt_integer_range_set_unsigned`, and `bt_logging_level`.
- Integration role: this is the contract that source/filter/sink components and message iterators use to exchange trace IR objects. The header is not just declarations; it is the normative protocol spec for ordering and feature gating by MIP version.
- Risks: API selection is highly state-dependent. Callers must choose the correct constructor based on stream-class packet support, default clock presence, and discarded-event/packet snapshot support. Many functions require “hot” objects before later successful calls freeze them. Message ordering and clock snapshot monotonicity are correctness-critical.
- Study notes: the regular-expression summaries near the end are the clearest concise model of valid per-stream sequences. There are visible documentation copy/paste hazards in some discarded-events preconditions referring to discarded packets properties; treat those spots cautiously and confirm against implementation if behavior matters.

## `sources/babeltrace/include/babeltrace2/graph/port.h`
- Purpose: public ABI for graph ports, the connection points between components.
- Important symbols: opaque `bt_port`, `bt_port_input`, `bt_port_output`; `bt_port_type`; helpers `bt_port_is_input()`/`bt_port_is_output()`; accessors for connection, owner component, name, and connection state; common and per-kind refcount APIs/macros; upcasts from specific port types to `bt_port`.
- Dependencies: `stdint.h` and `babeltrace2/types.h`; relies on opaque `bt_connection` and `bt_component`.
- Integration role: represents graph topology at runtime. Port creation is delegated to self-component APIs; this header is for inspecting and retaining ports once they exist.
- Risks: accessors mostly return borrowed references whose lifetime is tied to the port. Port names are immutable and only unique within a component/direction. `bt_port_borrow_connection_const()` may return `NULL`, so connection state must be checked.
- Study notes: this header is intentionally thin; the interesting behavior is in ownership/lifetime and in how private self-component APIs create ports.

## `sources/babeltrace/include/babeltrace2/graph/private-query-executor.h`
- Purpose: exposes the private query-executor type seen by component-class query methods.
- Important symbols: opaque `bt_private_query_executor`; single helper `bt_private_query_executor_as_query_executor_const()`.
- Dependencies: `babeltrace2/types.h` and the `__BT_UPCAST_CONST` macro infrastructure.
- Integration role: preserves method-specific private typing while allowing query methods to inspect the public, const query-executor view.
- Risks: the API is deliberately minimal; query methods should not assume mutability or ownership control through this handle.
- Study notes: use this together with `query-executor.h`; the private header exists mostly to bridge method signatures to the public read-only executor API.

## `sources/babeltrace/include/babeltrace2/graph/query-executor.h`
- Purpose: public ABI for running component-class query operations outside normal message flow.
- Important symbols: opaque `bt_query_executor`; constructors `bt_query_executor_create()` and `_create_with_method_data()`; `bt_query_executor_query_status`; `bt_query_executor_query()`; logging-level setter/getter; interrupter APIs `bt_query_executor_add_interrupter()`, `bt_query_executor_borrow_default_interrupter()`, `bt_query_executor_is_interrupted()`; refcount macros.
- Dependencies: `babeltrace2/types.h` and `babeltrace2/logging.h`; uses `bt_component_class`, `bt_value`, `bt_interrupter`, and status macros from the common ABI.
- Integration role: supports component-defined object discovery/introspection with immutable target object name, immutable params, optional raw method data, and mutable per-query logging/interruption state.
- Risks: callers must handle `AGAIN` and `UNKNOWN_OBJECT` as first-class outcomes. `params` may be `NULL` and then become `bt_value_null`. `method_data` is an untyped raw pointer with no ownership semantics here. Interrupters should be attached before starting a query.
- Study notes: the executor’s “stateful shell around one query” model is the key concept. Query methods see the executor indirectly through the private-query-executor upcast path.

## `sources/babeltrace/include/babeltrace2/graph/self-component-class.h`
- Purpose: private “self” views of component classes for class methods.
- Important symbols: opaque `bt_self_component_class` plus source/filter/sink specializations; upcasts to public `bt_component_class*` variants; upcasts from source/filter/sink self types to the common self-component-class type.
- Dependencies: `babeltrace2/types.h` and upcast macros.
- Integration role: enforces method-context typing while still letting class-method code call public read-only component-class APIs after upcasting.
- Risks: there is no stateful API here beyond type conversion; if a class method needs more behavior, it must come from other headers after upcasting.
- Study notes: this is a boundary-definition header more than a feature header; it clarifies the separation between class-method context and instance-method context.

## `sources/babeltrace/include/babeltrace2/graph/self-component-port.h`
- Purpose: private port views used inside component instance methods.
- Important symbols: opaque `bt_self_component_port`, `_input`, `_output`; `bt_self_component_port_borrow_component()`; `bt_self_component_port_get_data()`; upcasts to public `bt_port`, `bt_port_input`, `bt_port_output`; upcasts from typed self ports to common `bt_self_component_port`.
- Dependencies: `babeltrace2/types.h`.
- Integration role: lets instance methods navigate from a port to its owning self component and recover per-port user data attached when the port was created.
- Risks: port user data is raw `void *` with no lifetime/type guarantees. Returned component/port pointers are borrowed and framework-owned.
- Study notes: this pairs with `self-component.h`, which is where ports are actually added and named.

## `sources/babeltrace/include/babeltrace2/graph/self-component.h`
- Purpose: main private API for component instances inside initialization and connection callbacks.
- Important symbols: self component/source/filter/sink and configuration opaque types; `bt_self_component_add_port_status`; add-port APIs for source/filter/sink; borrow-port-by-index and borrow-port-by-name APIs; component user-data setters/getters; `bt_self_component_get_graph_mip_version()`; `bt_self_component_sink_is_interrupted()`; upcasts to public/self-common component types.
- Dependencies: `babeltrace2/types.h`; documented against public component port-count APIs.
- Integration role: this is the operational surface for building component topology, attaching component/port-local state, and adapting behavior to graph MIP version and sink interruption.
- Risks: port addition is restricted to specific lifecycle callbacks, and names must be unique per component/direction. User data is untyped. All port borrows are non-owning. The exposed MIP version implies components must gate newer features themselves.
- Study notes: the configuration opaque types are declared here but not manipulated here, so more configuration surface likely lives in adjacent headers. This file is central for understanding component-instance lifecycle constraints.

## `sources/babeltrace/include/babeltrace2/graph/self-message-iterator.h`
- Purpose: private API for message iterator methods.
- Important symbols: opaque `bt_self_message_iterator` and configuration type; `bt_self_message_iterator_borrow_component()`; `bt_self_message_iterator_borrow_port()`; iterator user-data setters/getters; `bt_self_message_iterator_is_interrupted()`; `bt_self_message_iterator_configuration_set_can_seek_forward()`; `bt_self_message_iterator_get_graph_mip_version()`.
- Dependencies: `babeltrace2/types.h`.
- Integration role: provides the runtime context from which message iterators emit messages, expose seekability, store iterator-local state, and adapt to graph interruption/MIP constraints.
- Risks: `set_can_seek_forward()` is only valid during iterator initialization, and the docs tie correctness to all messages carrying clock snapshots. Long-running iterators need to poll interruption explicitly. User data is raw `void *`.
- Study notes: message creation itself is not here; it is in `graph/message.h`, which requires a `bt_self_message_iterator *` and therefore makes this header part of the message-production path.

## `sources/babeltrace/include/babeltrace2/integer-range-set.h`
- Purpose: public ABI for unordered sets of inclusive signed/unsigned 64-bit integer ranges.
- Important symbols: opaque range types `bt_integer_range_unsigned`/`_signed`; abstract `bt_integer_range_set`; concrete `bt_integer_range_set_unsigned`/`_signed`; range getters and equality tests; set creation, add-range, borrow-by-index, set equality, abstract upcasts, and refcount helpers/macros.
- Dependencies: `stdint.h`, `stddef.h`, and `babeltrace2/types.h`.
- Integration role: shared utility container used by other APIs, explicitly including MIP version restriction in `graph/message.h`.
- Risks: sets are not normalized automatically, overlapping ranges are allowed, and there is no removal API. Equality is exact set-of-ranges equality, not “same numeric union” equality. Borrowed range pointers become invalid after set mutation.
- Study notes: documentation on `*_get_lower()`/`*_get_upper()` uses `@bt_pre_is_bool_val`, which looks like a doc copy/paste mistake rather than a real semantic precondition. Also, index-based access exposes storage order even though the set is described as unordered, so consumers should not depend on ordering.

## `sources/babeltrace/include/babeltrace2/logging-defs.h`
- Purpose: internal macro definitions for logging levels used by preprocessor conditionals.
- Important symbols: `__BT_LOGGING_LEVEL_TRACE`, `_DEBUG`, `_INFO`, `_WARNING`, `_ERROR`, `_FATAL`, `_NONE`.
- Dependencies: none beyond umbrella include discipline; intentionally has no include guard so repeated inclusion is safe.
- Integration role: feeds `logging.h` enum values and likely compile-time logging macro selection elsewhere in the project.
- Risks: the file explicitly says it is not API even though it is installed in headers. External code should rely on `bt_logging_level`, not these macro names. `__BT_LOGGING_LEVEL_NONE` being `0xff` means consumers should not assume dense/sequential levels.
- Study notes: repeated-include safety is deliberate and matters for macro-driven build configuration.

## `sources/babeltrace/include/babeltrace2/logging.h`
- Purpose: public logging-level ABI and runtime control over libbabeltrace2 global logging.
- Important symbols: `bt_logging_level` enum mapped to `logging-defs.h`; `bt_logging_set_global_level()`, `bt_logging_get_global_level()`, `bt_logging_get_minimal_level()`.
- Dependencies: `babeltrace2/logging-defs.h`.
- Integration role: controls library-wide internal logging, while explicitly not controlling component-instance logging, query-executor logging, or MIP-negotiation operation logging.
- Risks: runtime global level cannot enable statements compiled out by the build-time minimal level. The docs repeatedly warn that component/query logging is configured elsewhere, so assuming one knob controls all logging would be a design mistake.
- Study notes: this header is small but important for understanding the logging split: global lib logging here, per-query logging in `query-executor.h`, and per-operation logging parameters in other APIs.
