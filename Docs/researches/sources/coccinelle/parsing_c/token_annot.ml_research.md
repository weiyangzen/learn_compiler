# Research: sources/coccinelle/parsing_c/token_annot.ml

## Purpose
`token_annot.ml` implements a tiny annotation store attached to tokens via `Ast_c.info`. The comments indicate its main use is to steer pretty-printing decisions after AST transformations.

## Important APIs/data structures
- `type annot_key = Exclude_start | Exclude_end`: supported annotation keys.
- `type annot_val = Unit`: current payload is marker-only.
- `type annots = (annot_key * annot_val) list`: compact linked-list dictionary.
- `empty`: empty annotation set.
- `get_annot`: linear lookup returning an optional marker.
- `put_annot`: prepends a new key/value entry.

## Control flow
- The implementation is intentionally minimal:
  - `empty` returns `[]`;
  - `get_annot` uses `List.mem_assoc`/`List.assoc`;
  - `put_annot` conses a new pair onto the annotation list.
- There is no deduplication or overwrite logic beyond front-of-list shadowing.

## Dependencies
- Standard OCaml `List` helpers only; no external module dependencies are used in the implementation body.

## Integration points
- `type_c.ml` uses `Token_annot.empty` when synthesizing fake type infos.
- `pretty_print_c` and AST transformations rely on annotation presence to influence output decisions indirectly through `Ast_c.info`.
- Because `annots` is embedded in parse/type metadata, this module participates in any pass that creates fake tokens or mutates token annotations.

## Risks
- Lookup is O(n), which is acceptable only under the documented assumption that very few tokens carry very few annotations.
- `put_annot` can create duplicate keys; callers rely on “latest wins” behavior implicitly.
- The current value space is only `Unit`, so richer annotation needs require interface expansion.

## Test/build signals
- No local tests exist.
- Its small API is exercised indirectly by code that creates fake infos (`type_c.ml`) or consumes annotation tags during pretty printing.
