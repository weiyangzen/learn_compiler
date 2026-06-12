# Research: sources/gcc/gcc/c/c-parser.h

## Purpose
`c-parser.h` defines the public parser-side interface for GCC's C and Objective-C parser layer. It establishes the token representation consumed after preprocessing and lexical normalization, the parser-facing lookahead and error-handling API, and the lightweight enums that drive declarator parsing and expression precedence. The file is intentionally an interface boundary: it forward-declares `struct c_parser` instead of exposing parser internals, and comments explain that this abstraction exists partly to avoid `gengtype`/Objective-C issues around `vec<c_token>` handling.

## Important APIs and Data Structures
`enum c_id_kind` classifies `CPP_NAME` tokens into ordinary identifiers, typedef names, Objective-C class names, address-space identifiers, or non-identifiers. This is central to the C parser's ambiguity handling because C syntax often depends on whether a name is currently a type.

`struct c_token` is the core token object. It packs token kind (`cpp_ttype`), identifier classification (`c_id_kind`), keyword id (`rid`), pragma kind, source location, semantic `tree` value, and raw flags. Its `get_range()` and `get_finish()` helpers expose source-range information derived from `line_table`, showing that diagnostics and parser recovery rely on precise token spans.

`struct c_tree_token_vec_struct` mirrors a token-vector tree layout and is paired with `C_TOKEN_VEC_TOKENS`. The comment says it must match `c_tree_token_vec` in `c-decl.cc`, so this header participates in a deferred-parsing token-storage contract without making the structure GTY-managed here.

The parsing-shape enums are small but important:
- `c_dtr_syn` distinguishes normal, abstract, and parameter declarators, including the special typedef-name redeclaration rule described in the long comment for `C_DTR_PARM`.
- `c_parser_prec` defines operator precedence tiers used by expression parsing.
- `c_lookahead_kind` controls how unknown identifiers are biased during lookahead, toggling between "prefer type", "prefer identifier", and a declarator-specific middle mode.

The exported parser functions form the usable API surface:
- Token inspection and movement: `c_parser_peek_token`, `c_parser_peek_2nd_token`, `c_parser_peek_nth_token`, `c_parser_consume_token`, `c_parser_tokens_buf`.
- Syntactic checks and recovery: `c_parser_require`, `c_parser_skip_until_found`, `c_parser_error`, `c_parser_set_error`.
- Declaration/type probes: `c_parser_next_token_starts_declspecs`, `c_parser_next_tokens_start_declaration`, `c_token_starts_typename`, `c_keyword_starts_typename`.
- Inline convenience predicates: `c_parser_next_token_is`, `c_parser_next_token_is_not`, `c_parser_next_token_is_keyword`.
- Higher-level parse entry points: `c_parser_string_literal`, `c_parser_declarator`, `c_parser_declspecs`, `c_parser_type_name`, `c_maybe_parse_omp_decl`.

## Control Flow
The file outlines a parser pipeline centered on token lookahead. Callers peek tokens, classify them as declaration starters or typenames, and then dispatch into specialized parsing routines for declarators, declaration specifiers, type names, or string literals. The presence of `c_parser_require`, `c_parser_error`, `c_parser_skip_until_found`, and parser error-state setters shows that normal control flow is interleaved with explicit recovery paths rather than relying solely on hard failure.

Name ambiguity resolution is a recurrent control-flow concern. `c_id_kind`, `c_lookahead_kind`, and `c_token_starts_typename` indicate that many parser branches are decided by dynamic name classification, especially when parsing declarators and distinguishing declarations from expressions. `c_dtr_syn` adds another control-flow axis: the same syntactic form is interpreted differently depending on whether the parser is in ordinary, abstract, or parameter declarator context.

## Dependencies
This header depends on GCC-wide frontend types without including their definitions locally: `cpp_ttype`, `rid`, `pragma_kind`, `location_t`, `source_range`, `tree`, `vec`, and `line_table`. It also depends on helper functions like `get_range_from_loc`. The comments explicitly tie the lexer side to cpplib and `c-lex.cc`, and the parser side to old Bison-based actions plus influences from the C++ parser.

The deferred-token vector note creates a dependency on `c-decl.cc` layout compatibility. The `gengtype` note also makes this file sensitive to GCC garbage-collection/type-generation mechanics, especially in Objective-C-enabled builds.

## Integration Points
`c-parser.h` is the bridge between lexing and the C frontend parser. Upstream, it receives normalized tokens from cpplib plus `c-lex.cc`. Downstream, it feeds higher-level parser implementations that build GCC `tree` nodes and declarator/type structures declared elsewhere. `c_parser_string_literal` returns `c_expr`, and declarator/declspec routines return or populate `c_declarator`, `c_declspecs`, and `c_type_name`, so this header integrates directly with the type/declaration machinery defined in `c-tree.h`.

The API also exposes integration with OpenMP parsing through `c_maybe_parse_omp_decl`, and with Objective-C through identifier kinds and the lexer/gengtype comments. Error reporting integrates with GCC source-location infrastructure via `location_t` and `source_range`.

## Risks
The most visible risk is ambiguity management. If `id_kind` classification or `c_lookahead_kind` policy is wrong, the parser can silently choose declaration parsing when expression parsing was intended, or the reverse. The long `C_DTR_PARM` comment signals that parameter declarators are especially fragile because standard defect reports changed the typedef-name redeclaration rule over time.

Another risk is hidden structural coupling. `c_tree_token_vec_struct` must match another structure in `c-decl.cc`; layout drift would break deferred parsing in ways this header cannot enforce. The abstraction around `struct c_parser` also means users of the API must honor opaque parser invariants they cannot validate from here.

Error handling is another potential fault line. The dual `c_parser_error` declarations and explicit parser error-state setters suggest multiple error-reporting modes; misuse could desynchronize diagnostics, recovery, and parser state.

## Test/Build Signals
The file itself has no embedded tests, but it exposes several build/test signals:
- It is protected by `#ifndef GCC_C_PARSER_H`, so it is intended for wide inclusion.
- Multiple inline helpers imply compile-time type correctness matters for clients.
- Comments about `gengtype` and Objective-C indicate that successful builds across C and ObjC frontends are important compatibility signals.
- The explicit precedence enum, declarator-mode enum, and token-kind API suggest parser regression tests should stress typedef-name ambiguity, parameter declarators, string literal parsing, pragma tokens, and recovery paths using missing/required tokens.
