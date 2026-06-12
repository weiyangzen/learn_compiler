# Research: sources/cmake/Source/cmCMakePresetsGraphInternal.h

## Purpose
This internal header defines helper machinery used by presets parsing and graph resolution: macro expansion interfaces, condition node types, JSON helper entrypoints, and diagnostic checks.

## Important APIs/data structures
- Macro expansion core:
- `ExpandMacroResult` with `Ok`, `Ignore`, `Defer`, `Error`.
- `MacroExpander` interface and `MacroExpanderVector`.
- `ExpandMacros(...)` and `ExpandMacro(...)` declarations.
- Expander implementations:
- `BaseMacroExpander`
- `PresetMacroExpander<T>`
- `ImmediateMacroExpander<T>`
- `ExpandImmediateMacros<T>(...)`
- Condition hierarchy:
- `NullCondition`, `ConstCondition`, `EqualsCondition`, `InListCondition`, `MatchesCondition`, `AnyAllOfCondition`, `NotCondition`.
- JSON helper entrypoints for preset strings, vectors, bools, ints, maps, conditions, environment maps, and preset arrays.
- `CheckDiagnostics(...)` for configure-preset warnings/errors schema validation.

## Control flow
- This header encodes the division between immediate expansion and deferred expansion. `ImmediateMacroExpander` intentionally defers most macros while allowing version-dependent early handling for `fileDir`.
- Condition evaluation is polymorphic and macro-aware: evaluators accept expander vectors plus file version and return `cm::optional<bool>` so "disabled" and "error" are distinguishable.
- JSON helper declarations are structured so the specialized `ReadJSON*.cxx` files can bind per-field parsers while reusing common low-level validators.

## Dependencies
- `cmCMakePresetsGraph.h` for all preset types.
- `cmJSONHelpers.h`, `cmSystemTools.h`, and `Json::Value` for parsing and macro helpers.

## Integration points
- `cmCMakePresetsGraph.cxx` provides the implementations for the expansion and condition methods declared here.
- All `ReadJSON*.cxx` files call the helper declarations from this header to keep schema parsing consistent.

## Risks
- `ExpandMacroResult` semantics are subtle: `Ignore` means "disable/skip" in some call paths, not simply "unknown macro".
- The condition tree and macro expansion layers are deeply coupled to file-version rules, so adding a new macro namespace or condition type requires coordinated updates across several files.
- The macro-expander vector uses runtime polymorphism; ordering of expanders matters materially.

## Test/build signals
- Explicit template declarations for `ExpandImmediateMacros` signal that link-time instantiation must remain synchronized with the implementation file.
- Compile-time breakage is likely if helper signatures drift because the JSON readers bind many of them through templates and lambdas.
