# Research: sources/coccinelle/parsing_cocci/parse_aux.mli

## Purpose
`parse_aux.mli` defines the parser-helper contract consumed by the Coccinelle Menhir grammar. It exposes token payload aliases, AST-construction helpers, metavariable declaration builders, string parsing support, and convenience constructors for common statement/type forms.

## Important APIs/data structures
- Type aliases describing parser token payloads:
  `info`, `midinfo`, `cstrinfo`, `assignOpinfo`, `binaryOpinfo`, `expinfo`, `tyinfo`, `list_info`, `typed_expinfo`, `typed_expinfo_bitfield`, `pos_info`, `com_info`.
- Lexical metadata and token conversion:
  `make_info`, `clt2mcode`, `id2mcode`, `tok2mcode`, `sym2mcode`, `drop_bef`, `drop_aft`, `drop_pos`, `set_aft`.
- AST constructors for ellipses, operators, attributes, pointers/arrays, statements, loops, rule-name wrappers, initializers, scripts.
- Metavariable APIs:
  `lookup`, `check_meta`, `check_inherited_constraint`, `create_metadec`, `create_fresh_metadec`, `create_metadec_with_constraints`, `create_len_metadec`.
- String/script support:
  `parse_string`, `unfloatl`, `unfloatr`, `mk_script`.

## Control flow
- The interface reflects the grammar’s reduction pipeline:
  tokens carry tuple payloads, helpers convert them to `Ast0_cocci` nodes, metavariable constructors expand declarations, and higher-level statement/type helpers assemble larger subtrees.
- `contains_string_constant` is exported as mutable parser state so later phases can inspect whether structured string parsing occurred.

## Dependencies
- Public types depend heavily on `Ast_cocci`, `Ast0_cocci`, `Data`, and `Common.either`.
- Some signatures expose downstream semantic/type-carrying structures such as `Ast0_cocci.constraints`, `Ast_cocci.seed`, `Ast_cocci.list_len`, and `Ast0_cocci.typeC`.

## Integration points
- The `.mli` is the compile-time interface between `parse_aux.ml` and `parser_cocci_menhir.mly`.
- The exported constructors are also indirectly part of the parse pipeline contract used by `parse_cocci.ml`, because parsed `Ast0` trees and metadata need the exact shapes declared here.

## Risks
- This interface is broad and highly coupled; even small signature changes can cascade into Menhir grammar action failures.
- Multiple generic polymorphic tuple signatures (`drop_bef`, `drop_aft`, `drop_pos`) trade precision for convenience, which can hide accidental misuse until runtime.
- The exposure of mutable global state (`contains_string_constant`) increases phase coupling.

## Test/build signals
- Build success of the Menhir-generated parser is the primary signal that this interface still matches grammar actions.
- Since most exports are structural helpers, integration tests that parse representative `.cocci` files provide stronger validation than isolated unit tests.
- The large public surface suggests downstream modules will detect drift quickly through OCaml typechecking.
