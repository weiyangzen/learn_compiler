# Research: sources/gcc/gcc/custom-sarif-properties/state-graphs.cc

## Purpose
`custom-sarif-properties/state-graphs.cc` defines the SARIF property keys and enum-string mappings used for GCC diagnostic state graphs, especially memory-region and dynamic-allocation state annotations.

## Important APIs/data structures
- Graph/edge prefix exports:
  - `graph::prefix`
  - `edge::prefix`
- Node property descriptors:
  - `node::kind_prop`
  - `node::function`
  - `node::dynamic_extents`
  - `node::name`
  - `node::type`
  - `node::value`
  - `node::value_str`
  - `node::index`
  - `node::bits`
  - `node::num_bits`
  - `node::deallocator`
  - `node::expected_deallocators`
  - `node::dynalloc_state_prop`
- `json::enum_traits` specializations for:
  - `node::kind_t`
  - `node::dynalloc_state_t`
- Static lookup tables:
  - `node_kind_strs`
  - `dynalloc_state_strs`

## Control flow
- Property descriptors and prefix strings are initialized statically with their canonical SARIF key paths.
- The executable logic is in the `json::enum_traits` specializations:
  - `get_unknown_value` defines fallback enum values (`other` and `unknown`);
  - `maybe_get_value_from_string` linearly scans the string tables to parse serialized enum names;
  - `get_string_for_value` maps enum values back to their wire-format strings.
- There is no higher-level graph traversal here; the file acts as schema plus enum serialization support.

## Dependencies
- GCC core headers and `json.h`.
- Declarations from `custom-sarif-properties/state-graphs.h`.
- Uses `ARRAY_SIZE` and `strcmp` from the GCC/system support headers.

## Integration points
- Diagnostic/state-graph emitters use these descriptors to attach structured node and edge metadata to SARIF.
- The `json::enum_traits` hooks integrate directly with generic JSON enum-property machinery, enabling typed enum serialization without duplicating parsing logic elsewhere.
- Prefix exports suggest other code may compose additional property names relative to the graph/edge prefixes.

## Risks
- The enum-to-string arrays implicitly depend on enum declaration order. Reordering enum members without updating the arrays would silently corrupt serialization.
- `get_string_for_value` indexes directly by enum ordinal and assumes only valid values are used.
- Property-name changes would break external SARIF consumers expecting the current diagnostic-state schema.

## Test/build signals
- Template specialization correctness is a build signal: type mismatches or missing declarations would fail compilation.
- Functional confidence depends on SARIF tests that round-trip enum names and inspect emitted property bags.
- The fallback behavior in `get_unknown_value` offers a runtime resilience signal for unrecognized serialized values.
