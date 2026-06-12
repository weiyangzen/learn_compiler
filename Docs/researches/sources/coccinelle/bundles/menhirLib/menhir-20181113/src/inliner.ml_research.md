# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/inliner.ml

## Purpose
Performs IL-level function inlining for generated code, dropping unused private functions and inlining singly used or structurally simple global functions.

## Important APIs/Data Structures
- `class locals` tracks local identifiers that shadow globals.
- `inline_valdefs` is the core transformation on recursive `valdef` groups.
- Helper logic includes `visit`, `is_simple_arg`, `is_simple_app`, `instance`, `annotate`, and `inline`.
- Structure-wide traversal is handled by `inline_structure_item`, `inline_structure`, `inline_modexpr`.
- Public entry point `inline : IL.program -> IL.program`.

## Control Flow
`inline_valdefs` first tabulates global definitions, then performs a usage-discovery pass starting from public definitions, counting reachable global references while respecting local shadowing. In a second pass, it rewrites global applications: functions used once, or whose bodies are simple applications, are beta-reduced into `let` bindings; otherwise the callee definition is retained and enqueued. Type annotations are preserved with freshened type variables when semantic actions have not been type-checked yet. Top-level traversal only transforms recursive `SIValDefs`.

## Dependencies
Depends on `IL`, `CodeBits`, `Traverse`, `Misc`, `StringMap`, `StringSet`, `Front.ocaml_types_have_been_checked`, `Settings.code_inlining`, `Error.logC`, and `Time.tick`.

## Integration Points
This is a late code-generation optimization over Menhir’s internal IL, intended to reduce code size and eliminate dead helper functions before printing OCaml.

## Risks
The optimization assumes generated code has variable patterns where expected and that non-function globals are not targeted in function position. Local-shadow handling is explicit but narrow. Incorrect type-scheme freshening would create subtle type errors.

## Test/Build Signals
The module logs before/after function counts and emits an `Inlining` timing tick. Successful downstream OCaml compilation is the strongest correctness signal.
