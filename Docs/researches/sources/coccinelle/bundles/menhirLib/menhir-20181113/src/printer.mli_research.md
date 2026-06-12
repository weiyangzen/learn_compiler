# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/printer.mli

## Purpose
This interface exposes Menhir’s main `IL` pretty-printer for generated OCaml programs, expressions, and interfaces.

## Important APIs/Data Structures
- `Make` requires an output channel `f` and an optional `locate_stretches` destination filename.
- The resulting printer exposes `program`, `expr`, and `interface`.
- Convenience helpers `print_expr` and `string_of_expr` provide common non-locating instantiations.

## Control Flow
- Interface-only file; it describes the primary entry points rather than the recursive printer internals.
- `locate_stretches` is the notable control knob because it changes whether textual source stretches are wrapped in line directives.

## Dependencies
- Depends on `IL` types and standard output channels.
- Contracts closely with the `Stretch`-aware implementation behind the interface.

## Integration Points
- Code generators can instantiate `Make` for file emission.
- Debugging or ad hoc rendering can use `print_expr`/`string_of_expr` without manual functor setup.

## Risks
- The interface hides formatting details, so callers must trust printer semantics for precedence, comments, and source locations.
- Misconfigured `locate_stretches` can degrade diagnostics or readability even though the types still line up.

## Test/Build Signals
- The line-directive documentation shows this module is on the critical path for generated-code usability.
- Small surface area helps keep callers decoupled from printer implementation changes.
