# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/action.ml

## Purpose
This module represents semantic actions as structured IL expressions plus metadata needed for inlining, keyword rewriting, and source tracking.

## Important APIs/Data Structures
- `type t = { expr; filenames; keywords }` stores generated IL, origin files, and free position-keyword references.
- Constructors: `from_stretch`, `from_il_expr`.
- Transformers: `define`, `compose`, `bind`, and `rename`.
- Queries: `to_il_expr`, `filenames`, `keywords`, `has_syntaxerror`, `has_beforeend`.
- `type subst = (string * string) list` and `type sw = subject * where` support rename logic.

## Control Flow
Actions start either from raw textual stretches or direct IL. `compose` and `bind` build nested `let` forms through `CodeBits.blet`. `rename` first rewrites keyword metadata with `rename_keyword`, growing a simultaneous substitution as it goes, then materializes that substitution as a tuple-based `let/and` via `CodeBits.eletand` to avoid capture when domain and codomain overlap. Keyword-specific helpers keep `$syntaxerror` untouched and allow targeted subject/where rewrites.

## Dependencies
It depends on `Keyword`, `KeywordSet`, `IL`, and `CodeBits`.

## Integration Points
`cmly_write` serializes actions through `Action.to_il_expr` and `Action.keywords`. `codeBackend` inspects `has_syntaxerror` and `has_beforeend` to decide exception handling and position binding strategy in generated reduce functions.

## Risks
The substitution model is association-list based and assumes no duplicate domain entries. Incorrect keyword rewriting could misbind positional variables or trigger capture if simultaneous binding were replaced with sequential binding.

## Test/Build Signals
Key tests are: composed actions preserve filename lists, renaming handles overlapping substitutions without capture, `$syntaxerror` detection triggers backend exception-aware codegen, and `$endpos($0)` detection leads to before-end position binding.
