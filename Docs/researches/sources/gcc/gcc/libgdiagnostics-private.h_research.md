# Research: sources/gcc/gcc/libgdiagnostics-private.h

## Purpose
`libgdiagnostics-private.h` declares non-public extension entrypoints for `libgdiagnostics`, explicitly marked as intended only for `sarif-replay`. These functions expose implementation details that the stable public C API does not yet carry, such as SARIF property bags, path events with attached state graphs, and nesting-level control.

## Important APIs and Data Structures
- Property-bag setters added for ABI 3:
  - `private_diagnostic_graph_set_property_bag`
  - `private_diagnostic_node_set_property_bag`
  - `private_diagnostic_edge_set_property_bag`
- Extended path-event constructor for ABI 4:
  - `private_diagnostic_execution_path_add_event_3`
  - accepts physical/logical locations, stack depth, optional `diagnostic_graph *state_graph`, and a required `diagnostic_message_buffer *`.
- Nesting control for ABI 5:
  - `private_diagnostic_set_nesting_level`
- Forward declaration `namespace json { class object; }` shows that the property bags are internal JSON objects rather than generic key/value abstractions.

## Control Flow
This header contains declarations only. The expected flow is that internal replay code constructs normal public diagnostics objects and then uses these private hooks to attach richer SARIF-only metadata or restore previously serialized structure that the public API cannot express directly.

## Dependencies
- Includes `libgdiagnostics.h` and therefore depends on all public opaque types.
- Depends on C++ `std::unique_ptr` and the internal `json::object` type.
- Uses public parameter-annotation macros for nullability contracts.

## Integration Points
- `sarif-replay` is the explicit consumer named in the header comment.
- The corresponding implementations live in `libgdiagnostics.cc` and directly mutate internal graph/node/edge/path/diagnostic objects.
- ABI comments indicate versioned expansion of private functionality alongside the public library ABI.

## Risks
- The header explicitly warns these entrypoints are subject to removal without notice, so they are unsuitable for external consumers.
- Functions expose internal representation details such as JSON property bags and nesting-level state, increasing coupling to implementation.
- Because these routines bypass the narrower public model, misuse can create states that ordinary public API users cannot construct or validate.

## Test/Build Signals
- Build signals are mainly that `sarif-replay` or any internal caller still compiles and links against the matching library implementation.
- Runtime coverage should include replay of SARIF artifacts containing graph property bags, event state graphs, and nested diagnostics.
- Because the interface is private and versioned, ABI drift is a key regression signal.
