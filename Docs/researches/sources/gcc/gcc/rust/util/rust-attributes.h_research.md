# Research: sources/gcc/gcc/rust/util/rust-attributes.h

## Purpose
This header declares the Rust frontend’s builtin-attribute query API and the small metadata types used to classify compiler-recognized attributes by handling pass.

## Important APIs/data structures
- `Analysis::Attributes` with `is_known`, `valid_outer_attribute`, and `extract_string_literal`.
- `enum CompilerPass` describing where an attribute is handled: `EXPANSION`, `NAME_RESOLUTION`, `HIR_LOWERING`, `TYPE_CHECK`, `STATIC_ANALYSIS`, `CODE_GENERATION`, and `EXTERNAL`.
- `BuiltinAttrDefinition` stores `{name, handler}` and supplies `get_error`, `error_node`, and `is_error`.
- `BuiltinAttributeMappings` exposes singleton lookup over an internal `std::map`.
- Free function `lookup_builtin(const AST::Attribute &attribute)`.

## Control flow
- The header defines the shape of the lookup flow implemented in `rust-attributes.cc`: AST attribute input is normalized to a name, looked up in `BuiltinAttributeMappings`, and then classified by compiler pass.

## Dependencies
- Includes `rust-ast.h` for `AST::Attribute`.
- Includes `optional.h` for optional return values.

## Integration points
- Used anywhere attribute handling needs to distinguish builtin vs unknown attributes or to determine whether a builtin is relevant to the current pass.
- The `CompilerPass` enum is a cross-pass contract that other frontend components can switch on without depending on the implementation table.

## Risks
- The singleton-based API hides the actual builtin table, so call sites can only validate by name and pass classification, not richer schemas such as argument shape.
- `BuiltinAttrDefinition::error_node()` returns a mutable process-global object by reference, so misuse could accidentally mutate the sentinel.

## Test/build signals
- This header itself has no tests or executable logic.
- Link-time mismatch against `rust-attributes.cc` would surface quickly because every public function is declared here.
