# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/Printers.ml

## Purpose
Provides generic debug printers for incremental parser stacks, items, productions, and current states.

## Important APIs/data structures
`Make(I)(User)` is parameterized by an `IncrementalEngine.EVERYTHING` implementation and a user-supplied printing backend. Core exported helpers are `print_symbols`, `print_element_as_symbol`, `print_stack`, `print_item`, `print_production`, `print_current_state`, and `print_env`.

## Control flow
Printing is recursive and inspection-driven. `print_symbols` can optionally insert a dot at a given offset for LR item display. `print_stack` repeatedly uses `top` and `pop` to print bottom-to-top. `print_current_state` prints either a placeholder for initial states or the numeric state plus all items returned by `items`.

## Dependencies
Depends on the full incremental/inspection API from `IncrementalEngine` and on caller-provided output functions.

## Integration points
This module is a diagnostic layer for interactive debugging, parser introspection, and tooling built around inspection-enabled generated parsers.

## Risks
Initial states are printed as a temporary placeholder string, so diagnostics there are intentionally incomplete. Custom `print_element` behavior can diverge from symbol-based output if callers supply inconsistent formatting.

## Test/build signals
No dedicated tests are present. Runtime usefulness is easy to judge manually by invoking these printers on known parser states.
