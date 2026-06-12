# Research: sources/gcc/gcc/custom-sarif-properties/state-graphs.h

## Purpose
`custom-sarif-properties/state-graphs.h` declares the schema for SARIF properties that describe GCC diagnostic state graphs, including node kinds, dynamic-allocation states, and per-node metadata fields.

## Important APIs/data structures
- Namespace layout:
  - `custom_sarif_properties::state_graphs::graph`
  - `custom_sarif_properties::state_graphs::node`
  - `custom_sarif_properties::state_graphs::edge`
- Exported graph/edge prefix strings:
  - `graph::prefix`
  - `edge::prefix`
- Enum classes:
  - `node::kind_t` covering globals, code, function, stack, heap, thread-local, dynalloc-buffer, variable, field, padding, element, and fallback `other`
  - `node::dynalloc_state_t` covering `unknown`, `nonnull`, `unchecked`, `freed`
- Node property descriptors:
  - `kind_prop`, `function`, `dynamic_extents`, `name`, `type`, `value`, `value_str`, `index`, `bits`, `num_bits`, `deallocator`, `expected_deallocators`, `dynalloc_state_prop`
- Uses both textual and structured value properties:
  - `json::json_property` for generic JSON value payloads
  - `json::string_property` and `json::enum_property` for typed metadata

## Control flow
- The header contains no runtime logic, but it defines the conceptual control model for state-graph emitters:
  - choose a `kind_t` for each node;
  - attach optional metadata fields relevant to that kind;
  - track allocator state through `dynalloc_state_t`.
- The actual enum-string mapping and property definitions are deferred to `state-graphs.cc`.

## Dependencies
- Includes `json.h` because property types and enum-property templates are part of the public declaration surface.
- Depends on implementation-side `json::enum_traits` specializations to make the enum properties usable.

## Integration points
- Provides a typed contract for GCC diagnostics or analyzers that emit state-graph SARIF.
- The broad node taxonomy suggests integration with memory-model and ownership diagnostics rather than generic CFG output.
- Prefix exports enable adjacent code to create coordinated keys while preserving one namespace root for the feature.

## Risks
- The enum taxonomy is schema, so changing or reordering members is externally observable.
- Some fields are only meaningful for certain node kinds; the header documents that loosely but does not enforce misuse.
- Because `value` can hold arbitrary JSON while `value_str` holds a textual rendering, producers must keep the two representations consistent when both are emitted.

## Test/build signals
- Compilation requires matching enum-trait specializations and property definitions in `state-graphs.cc`.
- End-to-end SARIF tests are needed to confirm emitted nodes use the intended kind/state strings and field names.
