# Research: sources/gcc/gcc/diagnostics/logical-locations.h

## Purpose
`logical-locations.h` defines the tree-agnostic abstraction used by diagnostics to refer to semantic/logical locations such as functions, members, namespaces, JSON properties, or XML elements.

## Important APIs/Data Structures
- `logical_locations::kind` enumerates semantic location categories spanning executable code, XML/HTML, and JSON.
- `logical_locations::key` is a lightweight wrapper around `const void *`, representing an opaque client-owned identity token.
- `logical_locations::manager` is the abstract interpreter for keys and exposes hooks for names, qualified names, internal names, kind classification, path-output names, and parent relationships.
- `manager::function_p` is declared as a convenience query over `get_kind`.

## Control Flow
Clients provide a concrete `manager` subclass and emit `key` values that only make sense relative to that manager. Diagnostics sinks and path formatters later ask the manager to decode names, kinds, and parentage as needed. The header deliberately avoids allocation-heavy interface objects by making the key a trivial value type and pushing interpretation into manager virtual functions.

## Dependencies
The header depends on `label-text.h` for returned string wrappers and on standard GCC file/debug declarations pulled in by surrounding headers.

## Integration Points
Logical locations feed SARIF logicalLocation data, HTML diagnostic labels, and path-output function/frame naming. `paths::path` stores a logical-location manager reference, and sink code such as `html-sink.cc` and `paths-output.cc` consults it to group and label events.

## Risks
- Keys are explicitly not GC-aware or long-lived, so storing them beyond the lifetime of client IR objects is unsafe.
- Pointer ordering in `operator<` is only meaningful as a map key, not as semantic ordering.
- Every key is only meaningful relative to one manager instance; mixing managers silently corrupts interpretation.

## Test/Build Signals
The header itself has no tests, but selftest managers elsewhere in diagnostics exercise the abstraction. Successful integration is visible when path and HTML outputs can name functions or other logical entities without depending directly on `tree` internals.
