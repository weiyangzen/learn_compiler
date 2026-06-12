# Research: sources/gcc/gcc/go/gofrontend/go-linemap.h

## Purpose
- `go-linemap.h` defines the abstract source-location service used by the Go frontend. It gives the frontend a backend-supplied way to create, classify, stringify, and query source `Location` values without embedding GCC backend details into parsing or diagnostics code.

## Important APIs/Data Structures
- `class Linemap` is a pure abstract interface with lifecycle methods `start_file`, `start_line`, `get_location`, `stop`, `to_string`, `location_file`, and `location_line`.
- Protected virtual hooks `get_predeclared_location`, `get_unknown_location`, `is_predeclared`, and `is_unknown` define the special sentinel locations used throughout the frontend.
- `static Linemap* instance_` and the static convenience wrappers such as `predeclared_location()`, `unknown_location()`, and `location_to_string()` provide global access without explicitly threading a `Linemap*` through every call site.

## Control Flow
- A backend-specific subclass is instantiated exactly once. The constructor asserts that no prior `Linemap` instance exists and records itself in `instance_`.
- As the lexer reads a file, it calls `start_file`, then `start_line` for each source line, and requests per-token or per-column positions through `get_location`.
- After parsing is complete, the frontend calls `stop()` for cleanup. Diagnostic and metadata code can still use static query functions for already-created `Location` values.
- Special locations for predeclared names and unknown positions are retrieved through the static wrappers, which forward to the singleton backend implementation.

## Dependencies
- The header includes `go-system.h` and `go-location.h`.
- The contract depends on the backend defining a lightweight, copyable, orderable `Location` type in `go-location.h`.

## Integration Points
- `go-diagnostics` uses `Location` everywhere and relies on `unknown_location()` for formatting failures.
- `go.cc` passes a backend-created linemap into `Gogo` and explicitly calls `linemap()->stop()` once inline-function parsing is complete.
- Lexer and parser code depend on `start_file`, `start_line`, and `get_location` to attach source coordinates to AST nodes.

## Risks
- The singleton design is convenient but rigid. Any attempt to host multiple simultaneous frontend instances in one process would violate the constructor assertion.
- Static helper methods assume `instance_` is non-null and use `go_assert`, so callers cannot safely query locations before backend initialization or after premature teardown.
- Correctness depends on the backend's `Location` semantics matching the documented expectations of cheap copy, ordering, and distinguishable sentinel values.

## Test/Build Signals
- Constructor and static-wrapper assertions are the main runtime guards against misuse.
- Linkage and subclass completeness are strong build signals because any backend linemap implementation must satisfy every pure virtual method.
- End-to-end compilation is the effective validation path: incorrect line tracking would surface as wrong file/line diagnostics rather than compilation failure.
