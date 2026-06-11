## `sources/babeltrace/include/babeltrace2/graph/component.h`

- Purpose: public C API for graph component instances. It defines the three runtime component kinds (`bt_component_source`, `bt_component_filter`, `bt_component_sink`) plus the common `bt_component` view, with class/type queries, name/logging access, port access, and refcount helpers.
- Important symbols:
  - Type query: `bt_component_get_class_type()` plus inline helpers `bt_component_is_source()`, `bt_component_is_filter()`, `bt_component_is_sink()`.
  - Common access: `bt_component_borrow_class_const()`, `bt_component_get_name()`, `bt_component_get_logging_level()`.
  - Typed upcasts: `bt_component_source_as_component_const()`, `bt_component_filter_as_component_const()`, `bt_component_sink_as_component_const()`.
  - Typed port accessors: source exposes output ports only; sink exposes input ports only; filter exposes both, each by count, index, and name.
  - Lifetime helpers: `*_get_ref()`, `*_put_ref()`, and `*_PUT_REF_AND_RESET` / `*_MOVE_REF` macros for common, source, filter, and sink types.
- Dependencies/configuration:
  - Must be included through `<babeltrace2/babeltrace.h>` via `__BT_IN_BABELTRACE_H`.
  - Depends on `component-class.h`, `types.h`, and `logging.h`.
  - ABI-relevant use of `__BT_NOEXCEPT`, `__BT_UPCAST_CONST`, `bt_bool`, `bt_logging_level`, and opaque struct typedefs.
- Integration role: this is the core instance-facing graph API used after components are created by graph functions. It is the bridge between class-level definitions and runtime topology management.
- Risks:
  - Most returned objects are borrowed references whose validity is tied to the owning component lifetime.
  - Port-by-index calls require caller-side bounds discipline.
  - Port shape is type-specific; using the wrong typed API would be a contract violation.
  - Reference-move macros evaluate destination/source expressions multiple times in statement context; callers should pass simple lvalues.
- Study notes:
  - Components are explicitly non-constructible here; creation is delegated to graph APIs.
  - The file documents immutability of component name/logging level after graph insertion.
  - Fault model is mostly in `graph.h`; this header focuses on stable post-creation inspection and ownership.

## `sources/babeltrace/include/babeltrace2/graph/connection.h`

- Purpose: public API for a graph connection, modeled as a shared object linking one output port to one input port.
- Important symbols:
  - Opaque type: `bt_connection`.
  - Port access: `bt_connection_borrow_downstream_port_const()` and `bt_connection_borrow_upstream_port_const()`.
  - Lifetime helpers: `bt_connection_get_ref()`, `bt_connection_put_ref()`, `BT_CONNECTION_PUT_REF_AND_RESET`, `BT_CONNECTION_MOVE_REF`.
- Dependencies/configuration:
  - Must be included via `<babeltrace2/babeltrace.h>`.
  - Only includes `types.h`, so most structural coupling is through opaque types already declared there.
- Integration role: represents the runtime edge object produced by `bt_graph_connect_ports()` in `graph.h`; consumers can inspect endpoints but not mutate the link.
- Risks:
  - Endpoint access is borrowed-only; users must not outlive the connection/owning graph.
  - No mutation API exists here, so any code expecting reconnection/disconnection support is incompatible with this contract.
  - Macros again assume simple assignable expressions.
- Study notes:
  - This header is intentionally narrow: topology creation lives in `graph.h`, port semantics elsewhere.
  - The absence of setters reinforces the documented graph immutability once configured.

## `sources/babeltrace/include/babeltrace2/graph/graph.h`

- Purpose: top-level API for constructing, configuring, running, interrupting, and observing a trace-processing graph. This is the orchestration surface for the rest of the graph subsystem.
- Important symbols/configuration:
  - Creation: `bt_graph_create(uint64_t mip_version)` binds the graph to a specific Message Interchange Protocol version and provides a default interrupter.
  - Component instantiation: `bt_graph_add_source_component*`, `bt_graph_add_filter_component*`, `bt_graph_add_sink_component*`, plus `_with_initialize_method_data` variants. These return borrowed component references and freeze component class/params on success.
  - Simple sink shortcut: `bt_graph_add_simple_sink_component()` with user callback types:
    - `bt_graph_simple_sink_component_initialize_func`
    - `bt_graph_simple_sink_component_consume_func`
    - `bt_graph_simple_sink_component_finalize_func`
  - Topology: `bt_graph_connect_ports()` returns a borrowed `bt_connection`.
  - Execution: `bt_graph_run()` and `bt_graph_run_once()`.
  - Interruption: `bt_graph_add_interrupter()` and `bt_graph_borrow_default_interrupter()`.
  - Dynamic topology listeners: four `bt_graph_add_*_port_added_listener()` APIs plus related callback/status typedefs.
  - Lifetime helpers: `bt_graph_get_ref()`, `bt_graph_put_ref()`, `BT_GRAPH_PUT_REF_AND_RESET`, `BT_GRAPH_MOVE_REF`.
- Dependencies:
  - Must be included via `<babeltrace2/babeltrace.h>`.
  - Depends on `types.h` and `logging.h`; many other graph/component/value concepts are referenced through opaque types defined elsewhere.
- Integration role:
  - Central control plane: creates runtime components from component classes, checks MIP compatibility, wires ports into connections, then drives sink consumption round-robin.
  - Coordinates with interrupters and listeners, making it the hub between static plugin/class definitions and live message iterator execution.
- Risks:
  - The API has a strong phase model: once configured by first run, components/ports can no longer be added; misuse after configuration is invalid.
  - Any error during add/connect makes the graph faulty; afterwards only refcount ops are allowed.
  - Many functions return borrowed references, not owned ones.
  - Preconditions are extensive and semantically important: unique component names, params must be map values, supported MIP range must include graph MIP, ports must be unconnected and acyclic before connection.
  - `run()` / `run_once()` use `AGAIN` both for cooperative backpressure and interruption; callers must inspect interrupter state to disambiguate.
  - Documentation text has a likely typo in run preconditions for filters (“one `iport` and one `iport` are connected”); intended meaning appears to be one input and one output port, but the note should be treated cautiously.
- Study notes:
  - The header doubles as lifecycle documentation; reading it gives the intended execution model even without implementation.
  - The simple sink API is a convenience layer that hides a sink component class behind callbacks.
  - Listener APIs matter because components may add ports during initialization or in reaction to connections.

## `sources/babeltrace/include/babeltrace2/graph/interrupter.h`

- Purpose: shared cancellation/interruption primitive for graph execution and query execution, modeled as a single boolean state.
- Important symbols:
  - Opaque type: `bt_interrupter`.
  - Creation: `bt_interrupter_create()`.
  - State ops: `bt_interrupter_set()`, `bt_interrupter_reset()`, `bt_interrupter_is_set()`.
  - Lifetime helpers: `bt_interrupter_get_ref()`, `bt_interrupter_put_ref()`, `BT_INTERRUPTER_PUT_REF_AND_RESET`, `BT_INTERRUPTER_MOVE_REF`.
- Dependencies/configuration:
  - Must be included via `<babeltrace2/babeltrace.h>`.
  - Depends only on `types.h`.
- Integration role:
  - Shared between producer/consumer threads or signal handlers and long-running library operations.
  - `graph.h` uses it for cooperative interruption of sink/message-iterator execution loops.
- Risks:
  - This header specifies semantics, not concurrency guarantees; thread-safety details are not visible here and should not be assumed beyond documented intended use.
  - Multiple interrupters combine via logical OR at the graph/query level, so “resetting one” may not clear effective interruption if another remains set.
  - Borrowed default interrupters from owning objects must not outlive those owners.
- Study notes:
  - The API is intentionally minimal and side-effect free beyond state changes.
  - “AGAIN” is the expected interruption-facing status convention across related APIs.

## `sources/babeltrace/include/babeltrace2/graph/message-iterator-class.h`

- Purpose: developer-facing API for defining message iterator classes used by source and filter component classes. This is the ABI contract for iterator behavior.
- Important symbols/configuration:
  - Opaque type: `bt_message_iterator_class`.
  - Mandatory method type: `bt_message_iterator_class_next_method`; required at `bt_message_iterator_class_create()`.
  - Optional method types:
    - `bt_message_iterator_class_initialize_method`
    - `bt_message_iterator_class_finalize_method`
    - `bt_message_iterator_class_seek_beginning_method`
    - `bt_message_iterator_class_can_seek_beginning_method`
    - `bt_message_iterator_class_seek_ns_from_origin_method`
    - `bt_message_iterator_class_can_seek_ns_from_origin_method`
  - Setters: `bt_message_iterator_class_set_initialize_method()`, `_set_finalize_method()`, `_set_seek_beginning_methods()`, `_set_seek_ns_from_origin_methods()`.
  - Lifetime helpers: `bt_message_iterator_class_get_ref()`, `bt_message_iterator_class_put_ref()`, `BT_MESSAGE_ITERATOR_CLASS_PUT_REF_AND_RESET`, `BT_MESSAGE_ITERATOR_CLASS_MOVE_MOVE_REF`.
- Dependencies/configuration:
  - Must be included via `<babeltrace2/babeltrace.h>`.
  - Relies heavily on opaque self-types and status-code macros coming from the broader Babeltrace type system.
  - “Hot” precondition on setter APIs means setters are only valid before freezing.
- Integration role:
  - This is how component-class authors provide iterator behavior consumed later by `message-iterator.h` creation and operation APIs.
  - It defines sequencing, seeking, interruption, and initialization/finalization hooks for runtime iterators.
- Risks:
  - The method contracts are strict: `next` must emit at least one message on `OK`, preserve sequence rules, and ensure event fields are set.
  - Seek methods have call-order guarantees tied to corresponding `can_seek_*` methods; implementations that depend on extra hidden state transitions may break contract.
  - Optional `can_seek_*` methods default semantically to “always true” if omitted while seek methods exist; that can overstate capabilities if authors are careless.
  - The macro name `BT_MESSAGE_ITERATOR_CLASS_MOVE_MOVE_REF` looks like a naming typo and is ABI-visible in headers; downstream code must use the published spelling.
- Study notes:
  - The extensive prose here is effectively a behavioral spec for plugin authors.
  - `initialize` can set “can seek forward” through the iterator configuration object, enabling fallback time-seek behavior even without a dedicated seek-ns method.

## `sources/babeltrace/include/babeltrace2/graph/message-iterator.h`

- Purpose: runtime API for creating and operating message iterators, which are the actual transport mechanism for trace messages between components.
- Important symbols/configuration:
  - Opaque type: `bt_message_iterator`.
  - Creation:
    - `bt_message_iterator_create_from_message_iterator()` for filter-side chaining.
    - `bt_message_iterator_create_from_sink_component()` for sink-side consumption.
  - Component access: `bt_message_iterator_borrow_component()`.
  - Main operation: `bt_message_iterator_next()` returning a library-managed batch array and owned message references.
  - Seek capability/query operations:
    - `bt_message_iterator_can_seek_beginning()`
    - `bt_message_iterator_seek_beginning()`
    - `bt_message_iterator_can_seek_ns_from_origin()`
    - `bt_message_iterator_seek_ns_from_origin()`
  - Configuration query: `bt_message_iterator_can_seek_forward()`.
  - Lifetime helpers: `bt_message_iterator_get_ref()`, `bt_message_iterator_put_ref()`, `BT_MESSAGE_ITERATOR_PUT_REF_AND_RESET`, `BT_MESSAGE_ITERATOR_MOVE_REF`.
- Dependencies/configuration:
  - Must be included via `<babeltrace2/babeltrace.h>`.
  - Uses self-component/self-port types, message array typedefs, and status macros defined elsewhere.
- Integration role:
  - Consumes the class-level contracts from `message-iterator-class.h` and exposes them as concrete runtime operations for sinks and upstream filter iterators.
  - Forms the operational layer beneath graph execution: sink consume methods and filter iterator implementations both use this API.
- Risks:
  - `next()` transfers message ownership to the caller through the returned array; callers must release or move refs before the next iterator operation or destruction.
  - The returned message pointer array is library-managed and only stable until the next operation on that iterator.
  - After failed/non-OK seek operations, `next()` is invalid until another seek succeeds; callers must respect the state machine.
  - Creation requires connected input ports; constructing iterators too early in graph lifecycle is invalid.
- Study notes:
  - The header distinguishes two creation contexts clearly: sink methods versus iterator methods.
  - Seeking is intentionally two-step (`can_seek_*` then `seek_*`) with “no other operation in between” semantics, matching the guarantees described in the class header.
  - `can_seek_forward()` is a property query, not a seek operation; it exposes configuration derived during iterator initialization.
