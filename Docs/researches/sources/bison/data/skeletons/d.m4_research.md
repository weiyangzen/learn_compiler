# Research: sources/bison/data/skeletons/d.m4

## Purpose
`d.m4` implements Bison's D-language code-generation layer. It defines D-specific parser class syntax, token and symbol types, semantic-value access, parameter plumbing, and union-based semantic storage for the D runtime skeletons.

## Important APIs/Data Structures
- Action and formatting helpers: `b4_symbol_action`, `b4_sync_start`, `b4_list2`, `b4_percent_define_get3`, and `b4_percent_define_if_get2`.
- Parser declaration helpers: `b4_parser_class_declaration`, `b4_parser_class`, `b4_location_type`, and `b4_position_type`.
- D type and table helpers: `b4_int_type`, `b4_null`, and `b4_integral_parser_table_define`.
- Token/symbol generation: `b4_token_enums`, `b4_token_constructor_define`, `b4_declare_symbol_enum`, and `b4_symbol_kind`.
- Semantic-value infrastructure: `b4_value_type_setup`, `b4_symbol_value`, `b4_lhs_value`, and `b4_rhs_value`.
- Parameter and constructor plumbing: `b4_lex_param_decl`, `b4_parse_param_decl`, `b4_lex_param_call`, `b4_parse_param_cons`, and `b4_parse_param_vars`.
- Public API emitters: `b4_public_types_declare`, `b4_basic_symbol_constructor_define`, and `b4_symbol_type_define`.

## Control Flow
- The file starts by importing `c-like.m4` and redefining core action/syncline behavior for D syntax.
- It installs D-specific defaults for parser visibility, abstract/final/public modifiers, parser class naming, token representation, and type aliases.
- Token and symbol sections emit D enums, translated symbol names, and convenience constructors for user-visible tokens.
- The `api.value.type` section infers or validates semantic-value storage and supports union-style tagging similar to the C skeleton path.
- Later sections define how `$$`, `$n`, `@$`, and `@n` expand in D code and wire lexer/parse parameters into parser constructors and member variables.
- The final public-type section emits aliases and the `Symbol` struct API used by generated D parsers.

## Dependencies
- `c-like.m4` and the language-independent `bison.m4` macro set.
- D implementation skeletons such as `lalr1.d`.
- Grammar metadata including typed symbols, `%define` values, `%union`, and location support.

## Integration Points
- Forms the D analogue of `c.m4`/`c++.m4` for runtime skeleton expansion.
- Ties parser constructor signatures to `%parse-param` and `%lex-param`.
- Supplies token constructors and symbol wrappers that determine how D scanners and parsers exchange values.
- The file is aligned with the “experimental support” packaging note in `data/local.mk`.

## Risks
- D support appears less mature than C/C++; unsupported GLR is declared elsewhere and some helpers such as `b4_use` intentionally become no-ops.
- The union-style semantic handling relies on generated member-name matching and can be brittle when symbol typing changes.
- The parameter macros are quote-heavy and D-specific, which makes refactors easy to break.
- Because the feature is experimental, packaging may expose code paths that are less frequently tested.

## Test/Build Signals
- D backend enablement from `configure.ac` is the first build-time signal.
- Parser generation tests that use typed tokens, locations, and parse parameters give the strongest runtime coverage.
- Unsupported-mode tests should fail before reaching this file's runtime generation path because `d-skel.m4` blocks GLR usage.
