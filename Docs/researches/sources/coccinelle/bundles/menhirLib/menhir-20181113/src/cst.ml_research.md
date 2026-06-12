# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/cst.ml

## Purpose
Defines Menhir concrete syntax tree values and two renderers: a compact sexp-like printer and a pretty-printer using `Pprint`.

## Important APIs/Data Structures
- `type cst = CstTerminal of Terminal.t | CstNonTerminal of Production.index * cst array | CstError`.
- `print : out_channel -> cst -> unit` emits the compact linear form.
- `show : out_channel -> cst -> unit` emits formatted output through `Pprint`.
- Internal helpers `pcst`, `pcsts`, and `build` recursively traverse trees.

## Control Flow
The compact printer accumulates into a `Buffer`, printing terminals directly, nonterminals as bracketed lists headed by the production LHS name, and `error` for recovery leaves. The pretty-printer mirrors the same structural walk but builds `Pprint.document` values and delegates line breaking to `Channel.pretty`.

## Dependencies
Relies on `Grammar` for terminal/nonterminal/production metadata and on `Pprint` for formatted output.

## Integration Points
Reference interpretation and debugging paths can materialize parse trees with this type and hand them to either renderer. The printers intentionally use nonterminal names instead of full production identities for readability.

## Risks
The printed notation is only mostly unambiguous because `CstNonTerminal` prints the LHS nonterminal, not the exact production index. Deep trees also depend on recursive traversal with no explicit depth guard.

## Test/Build Signals
The module is simple and compile-time checked. Functional signals come from interpreter paths that request CST display, especially `Settings.interpret_show_cst`.
