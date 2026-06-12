# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/syntax.ml

## Purpose
This module defines Menhir's front-end abstract syntax for both partial grammars parsed from source files and fully joined grammars used after normalization.

## Important APIs/Data Structures
- Basic aliases model grammar vocabulary: `terminal`, `nonterminal`, `symbol`, `identifier`, `filename`, and `'a located`.
- Source-carrying objects rely on `Stretch.t`, `Stretch.ocamltype`, `Action.t`, and `Positions.t`.
- Old-rule syntax is represented by `parameter`, `producer`, `parameterized_branch`, and `parameterized_rule`.
- New-rule syntax is represented by `pattern`, `raw_action`, `expression`, `choice_expression`, `branch`, `seq_expression`, `symbol_expression`, and `extended_action`.
- Declaration and grammar aggregates are `declaration`, `partial_grammar`, and `grammar`.
- Token metadata is captured in `token_properties`, including associativity, precedence, declaration state, and attributes.

## Control Flow
- This file is almost entirely declarative: it encodes the data shapes that parsing, joining, desugaring, and later analyses consume.
- Comments describe a pipeline where token aliases are removed early, new-rule syntax is translated down to the old syntax on the fly, and partial grammars are joined into a normalized `grammar`.
- Mutable fields inside `token_properties` allow later passes to refine associativity, precedence, and declaration bookkeeping without replacing the whole record.

## Dependencies
- Depends on sibling infrastructure `Positions`, `Stretch`, `StringMap`, and `Settings`.
- Refers to external compiler/front-end modules such as `Action`, `InputFile`, `Keyword`, `Lexing`, and `NewRuleSyntax` in comments or type payloads.

## Integration Points
- This is the schema boundary between parsers and semantic passes.
- `reachability.ml` and other analyses operate on the normalized `grammar` maps and sets defined here.
- Code generation and interpretation use downstream grammar forms derived from these source-level structures.

## Risks
- The file carries several intentionally transitional representations, especially the coexistence of old and new rule syntaxes, which increases conceptual complexity.
- Some conventions are explicitly described as fragile, such as using quoted identifiers to denote token aliases before normalization.
- Mutable fields in `token_properties` allow incremental refinement but also create aliasing risk if multiple passes assume ownership.

## Test/Build Signals
- The extensive comments serve as the primary specification for grammar normalization stages.
- Because this file is just type definitions, regressions typically emerge as mismatches between parser output and downstream consumers rather than as local failures.
- The split between `partial_grammar` and `grammar` is a strong architectural signal that joining/desugaring is a first-class phase in Menhir.
