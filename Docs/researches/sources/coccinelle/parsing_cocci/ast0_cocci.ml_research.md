# Research: sources/coccinelle/parsing_cocci/ast0_cocci.ml

## Purpose
This module defines the core AST0 representation for parsed Coccinelle semantic patches, along with the wrapper metadata, tagging helpers, constructors, and small utility functions that later normalization, visitor, and matching passes depend on. It is the central typed model for parsed SmPL before later phases lower or enrich it.

## Important APIs/Data Structures
- Foundational metadata types:
- `arity = OPT | NONE`
- `token_info`, `position_info`, and `info`
- `mcodekind = MINUS | PLUS | CONTEXT | MIXED`
- `fake_mcode` and `'a mcode`
- Generic wrapper:
- `'a wrap` stores the node plus mutable/shared metadata such as `index`, `mcodekind`, optional expression type, dots-before/after state, test-position flags, and iso usage.
- Main AST families:
- identifiers, expressions, string fragments/formats, assign/binary operators, types, declarations, fields, enum declarations, initialisers, parameters, statements, directives, pragma info, case lines, exec code, top-level rules, dependencies, and the `anything` sum used by visitors and metadata extraction.
- Constructor/accessor utilities:
- `wrap`, `context_wrap`, `unwrap`, `rewrap`, `copywrap`, `make_mcode`, `make_minus_mcode`, `set_info`, `set_mcodekind`, `set_type`, `set_arg_exp`, `set_test_pos`, `set_test_exp`, `set_iso`, and many getters.
- Metadata utilities:
- `meta_pos_name`, `meta_names_of_ident`, `meta_names_of_expression`, `meta_names_of_typeC`, `meta_pos_constraint_names`.
- Formatting/introspection helpers:
- `string_of_binaryOp`, `string_of_assignOp`, `is_unknown_type`.

## Control Flow
- The first ~700 lines are mostly type definitions describing the full AST0 graph and associated metadata.
- The second half provides constructors and accessors that preserve wrapper identity while allowing node replacement or metadata mutation.
- `wrap` and `context_wrap` establish default metadata, differing mainly in the initial `mcodekind`.
- `rewrap` preserves metadata while replacing the underlying node; `copywrap` duplicates key mutable references for safe structural copying.
- `fresh_index` provides unique node/token indices through a global counter.
- `make_mcode`, `make_mcode_info`, and `make_minus_mcode` manufacture token wrappers for synthesized nodes.
- Meta-variable helper functions traverse selected node families to recover names needed by parser, isomorphism, or constraint logic.
- `lub_pure` merges purity/context classifications for metavariable reasoning.

## Dependencies
- `Ast_cocci`: shared semantic-patch enums and payload types such as replacements, counts, operators, base types, `adj`, `meta_name`, and `multi`.
- `Common`: used in helper functions for optional/default list handling.
- `Flag`: `set_iso` consults `Flag.track_iso_usage`.

## Integration Points
- This file is the schema that the parser, AST0 visitors/rebuilders, normalization passes like `arity` and `adjust_pragmas`, and later matching logic all share.
- Wrapper-preserving helpers are the standard way for transformation passes to rebuild nodes without dropping metadata.
- The `anything` tag family supports generic traversal/inspection layers that need a heterogenous node carrier.
- Global refs such as `rule_name` and `index_counter` indicate direct parser/runtime integration rather than a purely functional data model.

## Risks
- The representation mixes immutable structure with mutable refs inside wrappers and token kinds. That is powerful but makes aliasing behavior subtle.
- Many downstream modules will pattern match directly on these constructors, so schema changes are high blast-radius.
- Global mutable state (`rule_name`, `index_counter`) can complicate reentrancy or parallel parsing.
- Some helpers admit they are lossy or minimal, eg `make_mcode` comments that information has been lost.
- Because metadata such as `mcodekind`, type annotations, and iso info live in wrappers, incorrect copying can silently corrupt later analysis.

## Test/Build Signals
- This module is a core build dependency: changes here will compile-break many parser and transformation modules.
- The `.mli` provides an additional interface gate for public constructors and helpers.
- There are no local tests; stability is inferred from successful compilation and correct behavior of downstream AST0 passes.

