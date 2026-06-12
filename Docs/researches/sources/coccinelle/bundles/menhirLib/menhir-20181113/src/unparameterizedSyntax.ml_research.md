# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/unparameterizedSyntax.ml

## Purpose
Defines the AST used after Menhir expands parameterized nonterminals and desugars `%attribute` declarations into concrete attachment points.

## Important APIs/Data Structures
- Core records: `producer`, `branch`, `rule`, and `grammar`.
- Accessors `producer_identifier`, `producer_symbol`, and `producer_attributes`.
- Query helpers `tokens`, `typed_tokens`, `nonterminals`, `ocamltype_of_symbol`, and `ocamltype_of_start_symbol`.

## Control Flow
This file is mostly declarative. The executable logic is in the query helpers, which fold over grammar maps to derive lists of declared tokens, nonterminals, and symbol types.

## Dependencies
Depends on `Syntax`, `Positions`, `Stretch`, `StringMap`, and `StringSet`. Many fields reuse surface-syntax types such as `action`, `token_properties`, and precedence annotations.

## Integration Points
This AST is the bridge between expansion passes and later consumers such as `unparameterizedPrinter`. Any analysis after parameter elimination should target these record shapes.

## Risks
The file asserts that every start symbol has a type, so malformed inputs can trip `assert false` in `ocamltype_of_start_symbol`. Consumers must also respect that pseudo-tokens are filtered out of `tokens`/`typed_tokens`.

## Test/Build Signals
No tests live here. Breakage would primarily appear as type errors in downstream Menhir passes or incorrect grammar enumeration/printing behavior.
