# Research: sources/gcc/gcc/c-family/c-lex.cc

## Purpose

This file is the main lexer-side bridge between libcpp and GCC's C-family front ends. It initializes preprocessor callbacks, tracks file/line changes and timing statistics, implements feature-detection builtins like `__has_attribute`, and converts raw `cpp_token`s into GCC `tree` values and frontend-visible token kinds.

## Important APIs/data structures

- `init_c_lex()`: installs libcpp callbacks for line changes, identifiers, pragmas, PCH validation, builtin/attribute queries, source-date-epoch lookup, suggestions, and filename remapping.
- `get_fileinfo`, `update_header_times`, `dump_time_statistics()`: maintain per-file timing data in `splay_tree file_info_tree`.
- Callback set:
  - `cb_line_change`
  - `cb_ident`
  - `cb_def_pragma`
  - `cb_define`
  - `cb_undef`
- Token acquisition helpers:
  - `get_token`
  - `get_token_no_padding`
- builtin query handlers:
  - `c_common_has_attribute`
  - `c_common_has_builtin`
  - `c_common_has_feature`
  - `c_common_lex_availability_macro`
- Core lexer conversion path:
  - `c_lex_with_flags(tree *value, location_t *loc, unsigned char *cpp_flags, int lex_flags)`
  - literal helpers `interpret_integer`, `interpret_float`, `interpret_fixed`, `lex_string`, `lex_charconst`
- `conflict_marker_get_final_tok_kind`: small utility shared with parser conflict-marker peeking logic.

## Control flow

Initialization starts in `init_c_lex`, which seeds timing state and populates libcpp callback hooks on `parse_in`. As preprocessing progresses, callbacks update `input_location`, issue unknown-pragma warnings, emit DWARF macro info, and account for header-enter/leave timing in `fe_file_change`.

Feature-detection builtins are parsed directly from preprocessor tokens. `c_common_has_attribute` handles plain names, scoped attributes, special cases for standard and OpenMP attributes, and trailing-token cleanup. `c_common_has_builtin` and `c_common_has_feature` reuse `c_common_lex_availability_macro` to parse `__has_*` arguments with robust parenthesis consumption.

The main runtime path is `c_lex_with_flags`. It pulls a token from libcpp, loops past padding/comments, and then dispatches by `cpp_ttype`:

- names become GCC identifiers;
- numbers are classified by libcpp, then routed to integer, float, or fixed-point interpreters;
- strings may be concatenated and translated through `lex_string`;
- character constants go through `lex_charconst`;
- Objective-C `@` handling can splice the next token into an ObjC-specific token kind;
- pragmas, header names, and embedded raw data create specialized GCC trees;
- stray preprocessing punctuation and malformed characters become diagnostics, after which lexing retries.

Literal interpretation is substantial. `interpret_integer` chooses the narrowest valid C-visible type, handles `_BitInt`, suffixes, base-sensitive signedness rules, overflow diagnostics, and imaginary constants. `interpret_float` selects semantic/excess-precision types, supports decimal floating point and standardized/nonstandard suffixes, strips separators/suffix text before conversion, and diagnoses overflow/underflow. `lex_string` accumulates adjacent string tokens, records concatenation locations, and returns typed array string constants; `lex_charconst` chooses C vs. C++ character-constant types based on width and character count.

## Dependencies

- Preprocessor/libcpp interfaces from `c-common.h`, `c-pragma.h`, and token APIs such as `cpp_get_token_with_location`, `cpp_classify_number`, `cpp_interpret_string`, `cpp_interpret_integer`, `cpp_interpret_charconst`.
- GCC frontend/global facilities: `tree`, `input_location`, `line_table`, `lang_hooks`, diagnostics, target hooks, attribute tables, string pooling, type nodes, and timevars.
- Build/debug plumbing: `debug.h`, `flags.h`, `file-prefix-map.h`, `rich-location.h`, `timevar.h`.
- Data structures: `splay_tree` for file stats and various GCC `tree` builders for literal nodes.

## Integration points

- Sits on the hot path between libcpp tokenization and the C/C++ parsers.
- Serves both normal compilation and preprocess-only mode, with `get_token` streaming tokens back out through `c_pp_stream_token` when needed.
- Supports Objective-C tokenization details when `c_dialect_objc()` is active.
- Feeds debug hooks and precompiled-header validation through libcpp callback slots.
- Exposes builtin availability logic used during preprocessing for `__has_attribute`, `__has_builtin`, `__has_feature`, and `__has_extension`.

## Risks

- This file mixes callback plumbing, diagnostics, language-dialect conditionals, and literal semantics; small edits can affect many front-end modes.
- `c_lex_with_flags` is performance-sensitive and retry-heavy, so incorrect token backup/consumption can desynchronize parser and preprocessor state.
- Numeric literal handling is specification-dense. Signedness, suffix interpretation, target support, excess precision, `_BitInt`, and pre-C23/C++23 compatibility warnings all create edge-case risk.
- Objective-C `@` token splicing changes both token kind and source range; mistakes here can break downstream parser assumptions or diagnostics.
- Preprocess-only streaming behavior differs intentionally from normal compilation, which increases mode-specific bug surface.

## Test/build signals

- There are no file-local selftests in this unit.
- Strong signals come from successful frontend builds and GCC tests covering preprocessing callbacks, literal parsing, dialect warnings, Objective-C lexing, and `__has_*` builtins.
- Changes here are likely to shift diagnostics, token kinds, or constant folding inputs, so parser tests and warning-baseline tests are especially relevant.
