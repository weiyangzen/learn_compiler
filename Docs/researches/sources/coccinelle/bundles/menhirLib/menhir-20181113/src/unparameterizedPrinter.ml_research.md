# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/unparameterizedPrinter.ml

## Purpose
Pretty-prints an expanded Menhir grammar back into textual grammar syntax, with modes for normal Menhir output, ocamlyacc compatibility, and action-eliding/unit-action output.

## Important APIs/Data Structures
- Functor `Print(X)` parameterized by `Settings.print_mode`.
- Helpers for OCaml types, token types, bindings, attributes, precedence, rules, and `%on_error_reduce`.
- `print_semantic_action` converts branch actions via `Action.to_il_expr` and `Printer.print_expr`.
- Final entrypoint `print : Settings.print_mode -> out_channel -> grammar -> unit`.

## Control Flow
The printer emits grammar sections in a fixed order: parameters, preludes, starts, tokens, types, error-reduction declarations, grammar attributes, rules, and postludes. Mode checks suppress or rewrite unsupported constructs, especially for ocamlyacc and unit-action modes.

## Dependencies
Uses `Stdcompat`, `Printf`, `Positions`, `Syntax`, `Stretch`, `UnparameterizedSyntax`, `Settings`, plus helpers from `Misc`, `InputFile`, `Action`, `CodeBits`, and `Printer`.

## Integration Points
Consumes `UnparameterizedSyntax.grammar`, so it sits after grammar expansion/desugaring. It is the module responsible for producing redistributable grammar text or compatibility output for other parser generators.

## Risks
Ordering matters for precedence and reduce/reduce conflict behavior, so the branch/rule sorting logic is semantically significant. Multi-file source grammars can lose partial-order information when flattened, which the file explicitly notes but does not warn about.

## Test/Build Signals
No local tests are declared. Practical signals are successful Menhir bootstrap output, syntactically valid emitted grammars, and correct ocamlyacc-compatible generation when the compatibility mode is exercised.
