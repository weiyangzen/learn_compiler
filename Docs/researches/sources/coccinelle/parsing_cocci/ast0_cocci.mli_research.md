# Research: sources/coccinelle/parsing_cocci/ast0_cocci.mli

## Purpose
This interface publishes the AST0 semantic-patch representation and the essential wrapper/helper functions that the rest of the parsing and transformation pipeline uses. It is the public type contract for parsed SmPL before later compilation or matching stages.

## Important APIs/Data Structures
- Public type graph for AST0:
- metadata types such as `arity`, `token_info`, `mcodekind`, `position_info`, `info`, `fake_mcode`, and `'a mcode`
- wrapper type `'a wrap` and `dots_bef_aft`
- all major AST node families: `ident`, `expression`, `typeC`, `declaration`, `statement`, `directive`, `pragmainfo`, `top_level`, `rule`, `parsed_rule`, `dependency`, and `anything`
- Public helper API includes:
- tag constructors like `ident`, `expr`, `typeC`, `stmt`, `top`, etc
- wrapper utilities like `wrap`, `context_wrap`, `unwrap`, `rewrap`, `copywrap`
- metadata accessors/mutators such as `get_info`, `set_info`, `get_mcodekind`, `set_mcodekind`, `set_type`, `set_arg_exp`, `set_test_pos`, `set_test_exp`
- meta-variable helpers like `meta_pos_name`, `meta_names_of_ident`, `meta_names_of_expression`, `meta_names_of_typeC`
- token builders `make_mcode`, `make_mcode_info`, `make_minus_mcode`

## Control Flow
- The interface exposes AST0 as a wrapped, metadata-rich tree rather than a plain algebraic data type.
- Consumers are expected to manipulate nodes through `rewrap`/`copywrap` and accessor helpers so metadata survives transformations.
- The presence of global utilities like `fresh_index`, `rule_name`, and stringification helpers indicates that parser setup, normalization, and diagnostics all depend on this interface.

## Dependencies
- `Ast_cocci`: many exported variants embed core semantic-patch types from the lower-level AST module.
- `Common`-style helper types are part of some public signatures indirectly through wrapped payloads and constraints.

## Integration Points
- This `.mli` is the contract shared by parser output, AST0 visitor/rebuilder infrastructure, normalization passes (`adjacency`, `adjust_pragmas`, `arity`), and later matching logic.
- External modules can inspect or transform AST0 nodes without reaching into implementation-private details, as long as they stay within the published helper set.

## Risks
- The interface is large and highly coupled. Any schema evolution here propagates widely.
- Because mutable refs are part of the public wrapper representation, callers can observe and depend on mutation behavior that is hard to change later.
- Exposing so many constructors and helpers makes it difficult to enforce stronger invariants centrally.

## Test/Build Signals
- The interface is a major type-check boundary for the Coccinelle parsing pipeline.
- Changes to this file typically trigger broad downstream compile failures, making compilation the primary early warning signal.
- No standalone tests are declared here; correctness is validated indirectly through all AST0-consuming stages.

