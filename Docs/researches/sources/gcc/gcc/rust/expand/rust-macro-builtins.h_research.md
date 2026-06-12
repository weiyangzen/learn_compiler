# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins.h

## Purpose
Declares the builtin macro/derive enumeration and the `MacroBuiltin` registry interface used by the expansion subsystem.

## Important APIs/Data Structures
- `enum class BuiltinMacro`: covers utility macros, include/location macros, asm macros, placeholders, and derive names.
- `builtin_macro_from_string(const std::string&)`.
- `class MacroBuiltin` with:
  - `builtins` name-to-enum `BiMap`,
  - `builtin_transcribers` name-to-handler map,
  - one static handler declaration per implemented builtin macro,
  - fallback helpers `sorry` and `proc_macro_builtin`.
- `std::hash<Rust::BuiltinMacro>` specialization for hash-map use.

## Control Flow
This header defines the contract but not the registry population. Callers resolve a string name to `BuiltinMacro` or directly to a transcriber function through the static maps initialized in the paired `.cc`.

## Dependencies
- `optional.h`, `rust-ast.h`, `rust-builtin-ast-nodes.h`, `rust-ast-fragment.h`, `rust-location.h`, `bi-map.h`.

## Integration Points
- Used by `ExpandVisitor` to recognize builtin derives and by macro expansion to route invocations to transcriber handlers.
- Shared dependency for all builtin macro implementation files in this subset.

## Risks
- The enum mixes normal macros, derives, and unimplemented placeholders, so consumers must know which handling path is legal.
- The interface relies on global static maps, which can be fragile if initialization order ever changes across translation units.

## Test/Build Signals
No tests are defined here. Build correctness depends on the registry maps in the paired implementation matching these declarations and on handler signatures staying aligned with the macro expander.
