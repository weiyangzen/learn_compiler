# Research: sources/coccinelle/parsing_cocci/parse_aux.ml

## Purpose
`parse_aux.ml` is the parser-construction helper layer for the Coccinelle front end. It converts lexer line/classification tuples (`Data.clt`) and parser reductions into `Ast0_cocci` nodes, builds common statement/type forms, parses embedded string-format fragments, and validates/imports metavariable declarations used by the Menhir grammar.

## Important APIs/data structures
- `contains_string_constant : bool ref` records whether string constants were parsed into structured `Ast0.StringConstant` nodes.
- Metavariable token payload aliases such as `info`, `midinfo`, `typed_expinfo`, `list_info`, and `pos_info` encode the parser-side tuples carried by tokens.
- `make_info`, `clt2mcode`, `tok2mcode`, `sym2mcode` translate `Data.clt` lexical metadata into `Ast0_cocci.mcode`.
- AST constructors such as `meta_decl`, `meta_field`, `meta_stm`, `ifthen`, `forloop`, `whileloop`, `switch`, `ret`, `goto`, `seq`, `make_gcc_attr`, `pointerify`, `arrayify`.
- Metavariable declaration helpers `lookup`, `check_meta`, `create_metadec`, `create_metadec_with_constraints`, `create_len_metadec`, `create_fresh_metadec`.
- String parsing helpers `parse_string`, `parse_middle`, `string_metavariables`, and `mk_script`.

## Control flow
- Low-level constructors first normalize lexer classification tuples into token metadata via `make_info` and `clt2mcode_ext`.
- Grammar actions use focused builders for recurring forms:
  `mkedots`/`mkidots`/`mkfdots_one`/`mkenumdots` for ellipses, arithmetic/logical binary expressions, attribute wrappers, pointer and array type assembly, and control-statement builders.
- Inherited metavariable declarations flow through `lookup` and `check_meta_tyopt`, which compare the imported declaration shape against the current one and raise `Semantic_cocci.Semantic` on mismatch.
- `create_*metadec*` functions expand parser lists of local/inherited metavariable declarations into `Common.either` collections while registering length metavariables and constraints.
- String literals are parsed by `parse_string`: fast-path constant strings stay opaque when safe, otherwise `%`-driven fragments are split, parsed with `Parse_printf.get_format_string`, and reconstructed as `Ast0.StringConstant`.
- `mk_script` packages script-rule code with a generated key, optional OCaml `#line` directive, and resolved inherited metavariable bindings.

## Dependencies
- Core AST modules: `Ast0_cocci`, `Ast_cocci`.
- Parser semantics/shared state: `Data`, `Semantic_cocci`, `Flag`, `Flag_parsing_cocci`.
- Type compatibility and AST conversion helpers: `Unify_ast`, `Ast0toast`.
- String-format parsing: `Parse_printf`.
- Utility modules: `Common`, `Str`.

## Integration points
- The file is explicitly described as exported for `parser_cocci_menhir.mly`; most functions are grammar action helpers.
- `parse_cocci.ml` reads `Parse_aux.contains_string_constant` and relies on the metavariable/string helpers indirectly through parser reductions.
- Semantic validation depends on `Data.all_metadecls`, `Data.inheritable_positions`, and format-metavariable tables populated elsewhere in the parsing pipeline.

## Risks
- Many constructors assume very specific token shapes and use `failwith "cannot happen"` paths; malformed grammar reductions can crash hard rather than degrade gracefully.
- Inherited metavariable compatibility is strict and easy to break if new metavariable variants are added without extending `check_meta_tyopt`.
- String parsing manually updates offsets/columns and notes possible bugs around newline handling, so position metadata for complex format strings may drift.
- Shared mutable tables/refs (`Data.*`, `contains_string_constant`) make behavior order-sensitive across parsing phases.

## Test/build signals
- This module is interface-heavy: `parse_aux.mli` exposes a large surface, implying broad compile-time coupling to the parser grammar.
- Runtime failures are surfaced mainly as `Semantic_cocci.Semantic` or `failwith`, so parser/integration tests covering inherited metavariables, string formats, and control-form reductions are the main validation signal.
- The comment “used only by parser_cocci_menhir.mly” is a strong build signal that grammar compilation will fail quickly if signatures drift.
