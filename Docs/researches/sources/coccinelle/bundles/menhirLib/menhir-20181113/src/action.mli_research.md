# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/action.mli

## Purpose
This interface defines the abstract representation of Menhir semantic actions and the operations needed to transform and inspect them during grammar rewriting and code generation.

## Important APIs/Data Structures
- Abstract `type t`.
- Construction/combination API: `compose`, `bind`, `define`, `from_stretch`, `from_il_expr`.
- Renaming API: `type subst`, `type sw`, `rename`.
- Observation API: `to_il_expr`, `filenames`, `keywords`, `has_syntaxerror`, `has_beforeend`.

## Control Flow
Callers create actions from lexer stretches or IL, then compose or rename them during `%inline` processing before lowering to IL for code generation.

## Dependencies
It opens `Keyword` and references `IL`, `Stretch`, and `KeywordSet`.

## Integration Points
This is the stable abstraction boundary between grammar front-end transformations and backends such as `codeBackend` and `.cmly` serialization.

## Risks
Because `t` is abstract, all invariants about keyword tracking live in the implementation. Downstream users assume `keywords` stays synchronized with the IL expression.

## Test/Build Signals
Interface-oriented tests should verify that transformations preserve keyword/file metadata and that the inspection predicates match the lowered IL behavior.
