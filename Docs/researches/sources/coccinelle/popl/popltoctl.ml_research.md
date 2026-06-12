# Research: sources/coccinelle/popl/popltoctl.ml

## Purpose
Converts the simplified POPL AST into CTL formulas used by the matching engine. It encodes sequencing, alternatives, dots, witness tracking, and control-flow guards.

## Important APIs/Data Structures
Defines `cocci_predicate` and `formula`, exports `toctl`, and implements many CTL helpers including `predmaker`, `ctl_and`, `ctl_or`, `ctl_ax`, `ctl_au`, `ctl_seq`, `ctl_element`, `guard_ctl_seq`, and `guard_ctl_dots`. The `contains_modif` combiner uses `Visitor_ast` to inspect whether a rule element carries modification markers.

## Control Flow
Translation starts at `toctl`, which wraps `ctl_seq true ctl_true`. `ctl_seq` recursively composes sequence elements; `Term` nodes become `Match` predicates with an `AX` continuation, `Or` becomes `SeqOr`, existential nodes become `CTL.Exists`, and dots become guarded `AU` formulas that consult before/after context and control-flow escape cases like labels, goto, break, continue, and return.

## Dependencies
Depends on `Ast_popl`, `Ast_cocci`, `Visitor_ast`, `Ast_ctl`, `Lib_engine`, `Common`, `Wrapper_ctl`, and `Asttoctl2`.

## Integration Points
Consumes output from `insert_befaft` and `insert_quantifiers`. Produces `Asttoctl2.CODE` formulas that the broader matching engine can interpret.

## Risks
The logic is dense and encodes subtle control-flow assumptions, especially around dots and early exits. It also assumes no `PLUS` modifications can appear in contexts it inspects and uses several ad hoc simplifications and generated labels.

## Test/Build Signals
Compilation is only a baseline. Real confidence requires semantic tests over rules with dots, branches, and control-flow statements, because regressions here are likely to be logical rather than structural.
