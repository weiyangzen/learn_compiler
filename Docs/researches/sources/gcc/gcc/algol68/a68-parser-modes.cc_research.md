# Research: sources/gcc/gcc/algol68/a68-parser-modes.cc

## Purpose
This file manages Algol 68 mode (`MOID_T`) construction, deduplication, equivalence binding, well-formedness checking, and derivation of related modes. It turns parser declarers and denotations into canonical mode objects that later semantic and lowering phases can compare by pointer identity.

## Important APIs/data structures
- Public or externally used helpers:
  - `a68_count_pack_members`
  - `a68_renumber_moids`
  - `a68_search_equivalent_mode`
  - `a68_register_extra_mode`
  - `a68_create_mode`
  - `a68_add_mode`
  - `a68_contract_union`
  - `a68_absorb_union_pack`
  - `a68_add_mode_to_pack`
  - `a68_add_mode_to_pack_end`
  - `a68_make_moid_list(MODULE_T *mod)`
- Key internal builders:
  - `get_mode_from_declarer`, `get_mode_from_routine_text`, `get_mode_from_operator`, `get_mode_from_denotation`, and `get_modes_from_tree`.
  - `compute_derived_modes` for deflexed/name/multiple/trim/rowed relations.
  - `is_well_formed` implementing Lindsey’s ying-yang check for recursive mode legality.
- Main data structures are `MOID_T`, `PACK_T`, `NODE_T`, `TAG_T`, and `MODULE_T`, with relation fields such as `EQUIVALENT`, `DEFLEXED`, `NAME`, `MULTIPLE`, `SLICE`, `ROWED`, and `TRIM`.

## Control flow
- Low-level mode creation starts with `a68_create_mode` and `a68_add_mode`, which allocate and then canonicalize modes against the global mode chain via `a68_register_extra_mode`.
- Declarer analysis is recursive:
  - `get_mode_from_declarer` recognizes standard indicants, `VOID`, `LONG`/`SHORT` sizeties, `REF`, `FLEX`, rows/formal bounds, `STRUCT`, `UNION`, and `PROC`.
  - Pack collectors traverse declarer subtrees to assemble field lists or parameter packs before constructing compound modes.
- `get_modes_from_tree` walks the finished syntax tree and annotates declarers, denotations, generators, routine texts, and operator plans with their computed modes.
- `a68_make_moid_list` is the main module-level driver:
  - clears existing node-mode annotations,
  - collects modes from the syntax tree,
  - attaches procedure-variable reference modes,
  - connects indicant placeholder modes to their declarer equivalents,
  - validates well-formedness of declared and applied modes,
  - aborts further derivation if syntax/mode errors already exist.
- If validation succeeds, `compute_derived_modes` repeatedly normalizes and enriches the mode graph:
  - flattens and contracts unions,
  - computes deflexed, name, multiple, trim, slice, and rowed relations,
  - binds equivalent modes back into syntax-tree nodes and tags,
  - generates derived row/ref variants,
  - merges newly equivalent modes until the mode graph stabilizes or ten iterations are reached.
- Final cleanup initializes postulates and sorts union packs.

## Dependencies
- Includes `a68.h` and `a68-pretty-print.h`.
- Depends on parser output shapes established by `a68-parser-bottom-up.cc`, especially node kinds like `DECLARER`, `ROUTINE_TEXT`, `PROCEDURE_VARIABLE_DECLARATION`, and denotation nodes.
- Uses many semantic helpers from elsewhere: `a68_prove_moid_equivalence`, `a68_find_tag_global`, `a68_is_firm`, `a68_is_subset`, `a68_depref_completely`, `a68_sort_union_packs`, and standard mode globals such as `M_INT`, `M_ROW_CHAR`, and `M_FLEX_ROW_CHAR`.

## Integration points
- Consumes the fully reduced parse tree and symbol tables to produce the compiler’s canonical mode universe.
- Module revelation import in `a68-parser-extract.cc` relies on `a68_register_extra_mode` to preserve pointer-identity uniqueness across imported and local modes.
- Debug and diagnostic facilities consume the resulting mode graph via `a68_moid_to_string` and dump helpers.
- Later semantic and lowering phases depend on the invariant noted in revelation import: equivalent modes must be comparable by pointer value once canonicalized.

## Risks
- This file encodes deep invariants about mode identity and equivalence. A bug in deduplication or equivalence resolution can corrupt the entire front end because many later checks compare modes by pointer.
- Derived-mode computation is iterative and complex; subtle cycles or missed stabilization conditions could produce nontermination or partially resolved graphs.
- Well-formedness checking mixes recursive mode legality, `VOID` propagation, and self-reference handling, so regressions can be difficult to localize.
- Many helpers mutate both mode objects and AST nodes in place; ordering mistakes can create transiently inconsistent state that only surfaces later.
- Flexible mode validation is deferred until after derived-mode work, so malformed `FLEX` declarers may propagate farther than ideal before being rejected.

## Test/build signals
- Build signal is successful compilation with all mode helpers, standard-mode globals, and parser attributes available.
- Runtime signals include:
  - canonical pointer equality for equivalent modes,
  - correct mode annotations on declarers/denotations/routine texts,
  - valid derived relations such as `DEFLEXED`, `NAME`, and `ROWED`,
  - meaningful diagnostics for malformed recursive, union, and flexible modes.
- High-value regression tests would cover imported modes, recursive indicants using `SELF`, unions with duplicate or firmly related members, procedure variables, row/flex combinations, and denotation sizety handling.
