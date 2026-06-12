# Research: sources/coccinelle/parsing_c/ast_c.ml
## Purpose
Defines the concrete AST and token-info model used by the C/C++ parser layer, including semantic placeholders, comment attachments, preprocessor-aware nodes, and helper constructors/utilities for later annotation, CFG construction, matching, and unparsing.

## Important APIs/data structures
- The mutually recursive `type` family models names, types, expressions, statements, declarations, definitions, preprocessor directives, includes, `#ifdef` guards, and whole programs.
- `info`, `parse_info`, `danger`, and wrapper aliases (`wrap`, `wrap2`, `wrap3`) preserve token origin, fake/expanded token state, annotations, comments, and duplication-safety metadata.
- Constructor/helpers such as `mk_e`, `mk_ty`, `mk_st`, `fakeInfo`, `unwrap_*`, `rewrap_*`, `get_type_expr`, `set_type_expr`, `compare_pos`, `str_of_name`, and include/comment accessors are the main operational API consumed by sibling modules.

## Control flow
- The file is mostly declarative type definition followed by utility functions.
- Utility flow clusters are: initialization of empty/default values, fake-token generation, wrapper extraction/rewrapping, source-position inspection, abstract-line and alignment helpers, comma-list normalization, name/include stringification, and comment/annotation access.
- Several helpers intentionally mutate refs inside AST nodes, eg `set_type_expr`, annotation writers, and shared `info` records used across AST and token streams.

## Dependencies
- Depends directly on `Common`, `Ast_cocci`, `Token_annot`, and `Token_c` through embedded types and metadata handling.
- Many helper conventions assume behavior from parser-side modules such as `Parsing_hacks`, `type_annotater`, comment annotation, and unparsing.

## Integration points
- `comment_annotater_c` fills `comments_tag`.
- `danger` updates `danger` refs for duplicated declaration tokens.
- `control_flow_c` and `control_flow_c_build` consume statement/declaration/definition forms and positional helpers.
- CPP modules rely on `Define*`, include, and `ifdef` representations plus fake/expanded token support.

## Risks
- Shared mutable refs inside `info` and expression/type annotations make aliasing intentional but easy to misuse.
- Fake-token uniqueness relies on global `nonpos` state; parsing the same file repeatedly without the expected resets can shift identities.
- AST shape is deliberately broad to support C, C++, GCC extensions, and Coccinelle-specific constructs, which increases downstream case-analysis burden.

## Test/build signals
- Strong build signal comes from the matching `.mli`, which exports a large surface that downstream modules must compile against exactly.
- The many helper/accessor functions are low-level infrastructure; regressions typically surface indirectly via parser, CFG, comment, or unparser failures rather than unit tests in this file.
