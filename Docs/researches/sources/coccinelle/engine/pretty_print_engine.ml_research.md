# Research: sources/coccinelle/engine/pretty_print_engine.ml

## Purpose
This module provides engine-specific pretty-printers for metavariable bindings, predicates, and CTL formulas. It is primarily diagnostic infrastructure.

## Important APIs/Data Structures
- `pp_binding_kind` and `pp_binding` print normal `Ast_c` metavariable bindings.
- `pp_binding_kind2`, `pp_binding2`, and `pp_binding2_ctlsubst` print the engine-extended binding forms.
- `pp_predicate` and `predicate_to_string` render `Lib_engine.predicate`.
- `pp_ctlcocci` delegates CTL pretty-printing to `Pretty_print_ctl` with engine-aware predicate rendering.

## Control Flow
The module dispatches over binding and predicate variants and forwards concrete AST payloads to `Pretty_print_c`. `pp_ctlcocci` toggles `Pretty_print_cocci` plus/minus flags based on caller preference, then prints the CTL formula in a formatting box.

## Dependencies
It depends on `Common.Infix`, `Lib_engine`, `Ast_c`, `Ast_ctl`, `Pretty_print_c`, `Pretty_print_cocci`, and `Pretty_print_ctl`. The module sits at the intersection of engine data structures and generic printers.

## Integration Points
Transformation conflict reporting in `transformation_c.ml` uses this printer for environments. CLI flags like `--show-bindings`, `--show-ctl-text`, and related debugging flows eventually rely on these functions.

## Risks
This printer must stay in sync with every binding or predicate variant in `Lib_engine`; otherwise diagnostics become incomplete or compilation fails. It also mutates global printing flags in `Pretty_print_cocci`, so concurrent or nested printing contexts could interfere with each other.

## Test/Build Signals
The module is mostly exercised indirectly through debug output and CTL display options. Build failures are likely if engine variants evolve without corresponding print support.
