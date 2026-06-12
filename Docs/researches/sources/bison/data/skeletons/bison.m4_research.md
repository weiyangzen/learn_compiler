# Research: sources/bison/data/skeletons/bison.m4

## Purpose
`bison.m4` is the language-independent macro foundation for Bison skeleton expansion. It provides generic output control, diagnostics, symbol and type iteration, syncline handling, `%define` and `%code` plumbing, default values, and post-expansion validation that language-specific skeletons build on.

## Important APIs/Data Structures
- Output and silent-evaluation helpers: `b4_output_begin`, `b4_output_end`, `b4_divert_kill`, and `b4_define_silent`.
- Diagnostic emitters: `b4_cat`, `b4_error`, `b4_warn`, and related location-aware helpers.
- Symbol/type traversal macros: `b4_symbol_foreach`, `b4_symbol_map`, `b4_symbol_actions`, `b4_type_foreach`, and `b4_token_visible_if`.
- User-code and provenance helpers: `b4_syncline`, `b4_user_code`, `b4_define_user_code`, and generated `b4_user_*` macros.
- `%define` accessors and validators: `b4_percent_define_get`, `b4_percent_define_ifdef`, `b4_percent_define_flag_if`, `b4_percent_define_default`, `b4_percent_define_check_kind`, and `b4_percent_define_check_values`.
- `%code` helpers: `b4_percent_code_get` and `b4_percent_code_ifdef`.
- Global flags and defaults: `b4_parse_error_case`, `b4_union_flag`, `b4_variant_flag`, default location coordinates, and `m4_wrap_lifo`-registered user-name validation.

## Control Flow
- The file begins with low-level M4 text-manipulation helpers and licensing/identification emitters.
- It defines generic output and diagnostic machinery used by all later skeleton stages.
- Mid-file sections build the grammar metadata API: symbol iteration, token visibility, type grouping, and syncline-aware user code insertion.
- The `%define` and `%code` sections form the central configuration layer, recording which user options a skeleton actually consumes and validating kinds and allowed values.
- After defaults are installed, common feature switches such as `locations`, `parse.trace`, and `api.token.raw` are turned into convenience predicates.
- A final wrap hook checks whether user-supplied `%define` variables and `%code` qualifiers were used, then explicit sanity checks reject incompatible option combinations.

## Dependencies
- GNU M4 and m4sugar primitives such as `m4_map`, `m4_foreach`, `m4_wrap_lifo`, and quoting helpers.
- Grammar “muscle” variables injected by Bison, including symbol tables, counts, `%define` values, and user code blocks.
- Language-specific overrides for macros like `b4_comment`, `b4_sync_start`, and semantic-value accessors.

## Integration Points
- Every language skeleton in this subset either includes `bison.m4` directly or relies on macros defined here through layered includes.
- It is the contract layer between Bison's internal grammar metadata and emitted parser source code.
- The `%define` usage tracking means downstream skeletons participate in validating user grammar options, not just code generation.
- The disabled `b4_sync_end` behavior intentionally reduces generated-source dependencies on skeleton file paths.

## Risks
- The file is highly quote-sensitive; incorrect macro expansion order can easily corrupt emitted code or diagnostics.
- Many macros have side effects such as recording option usage, so seemingly harmless reads can alter validation behavior.
- Undefined `%define` lookups are treated as skeleton errors in several paths, which makes refactors brittle.
- User-visible configuration compatibility is centralized here; regressions can affect multiple target languages at once.

## Test/Build Signals
- Any parser generation path that expands a skeleton exercises this file.
- Errors emitted as `@complain(...)` or `@warn(...)` directives are a direct signal that its validation paths fired.
- Tests around `%define`, `%code`, parser tracing, locations, and unused-option diagnostics are especially coupled to this file.
