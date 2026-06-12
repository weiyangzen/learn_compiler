# Research: sources/coccinelle/ctl/pretty_print_ctl.ml

## Purpose
Pretty-prints CTL formulas into readable textual form, including `Let` bindings, direction/strictness markers, negation, and wrapped predicate display.

## Important APIs/Data Structures
The main API is `pp_ctl`. Internal helpers manage local let-binding environments, binary operator formatting, directional markers, and parenthesized subformula rendering.

## Control Flow
The printer recursively descends the `generic_ctl` tree, optionally inlines `Ref` bindings from the environment, consults `Flag_ctl.partial_match` for strictness rendering, and emits tokens through `Format`.

## Dependencies
Depends on `Common`, `Format`, `Ast_ctl`, and `Flag_ctl`.

## Integration Points
Supports debugging, test output, and developer inspection of generated CTL formulas, making it the human-facing counterpart to the AST and engine modules.

## Risks
Printer drift is the main hazard. Misleading serialized formulas can send debugging in the wrong direction even if the engine itself is correct.

## Test/Build Signals
Compilation against `Ast_ctl` and readable output in tests/debug traces are the main signals.
