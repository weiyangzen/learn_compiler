# Research: sources/gcc/gcc/algol68/a68-pretty-print.h

## Purpose
This header defines Algol-68-specific pretty-print token wrappers for GCC diagnostics. It lets the front end feed modes, attributes, symbols, sorts, and source-line descriptions into GCC's pretty-printer using custom `%e`-style formatting.

## Important APIs/data structures
- Base wrapper `a68_format_token`, derived from `pp_element`, owns a heap string `m_str` and exposes a nested `value` object used by GCC pretty-print phase 2.
- Specialized token types:
  - `a68_moid_format_token`
  - `a68_opmoid_format_token`
  - `a68_attr_format_token`
  - `a68_construct_format_token`
  - `a68_symbol_format_token`
  - `a68_sort_format_token`
  - `a68_line_format_token`
- These wrappers depend on front-end data such as `MOID_T`, `NODE_T`, `LINE_T`, and `enum a68_attribute`.

## Control flow
- Each token type constructs a human-readable `m_str` from the supplied front-end object.
- `a68_format_token::add_to_phase_2` packages the token as `pp_token_custom_data` so GCC's diagnostic engine can render it later.
- The nested `value` type supports both raw dumping (`dump(FILE*)`) and conversion to standard token lists (`as_standard_tokens`), allowing the same token to participate in normal pretty-print flows.
- Symbol and line token constructors do extra normalization: symbols try to preserve source spelling from `NCHAR_IN_LINE`, and line tokens special-case standard-environment and same-line messages.

## Dependencies
- Includes GCC pretty-print infrastructure: `pretty-print.h`, `pretty-print-format-impl.h`, and `pretty-print-markup.h`.
- Depends on many front-end helpers and globals through `a68.h`: `a68_moid_to_string`, `a68_find_keyword_from_attribute`, `a68_strop_keyword`, `a68_attribute_name`, `OPTION_STROPPING`, and node/line macros.
- Uses allocation helpers like `xstrdup`/`xmalloc` and GCC assertions.

## Integration points
- Included by parser files that emit rich diagnostics, notably the top-down parser and tax collector.
- Bridges front-end semantic objects to GCC's generic diagnostic formatting without forcing callers to pre-render strings manually.
- Encodes Algol 68 presentation rules, such as stropping-aware keyword text and special display of `VOID` operator modes as `UNION (VOID, ..)`.

## Risks
- Memory ownership is manual inside a header-defined class hierarchy; misuse or copying outside the intended pattern could leak or double-free `m_str`.
- Rendering logic depends on global front-end state such as current stropping mode and keyword tables, so diagnostics can vary by compilation options.
- `a68_symbol_format_token` assumes source and normalized symbol text can be aligned character-by-character; that could produce odd output for nontrivial normalization cases.

## Test/build signals
- As a header-only diagnostic helper, its main build signal is successful inclusion from multiple parser translation units and compatibility with GCC's pretty-print APIs.
- Runtime verification is primarily diagnostic quality: error messages should show correct Algol 68 keywords, modes, and line references.
- The code uses virtual overrides and GCC formatting infrastructure, so C++ type-checking in normal builds provides meaningful coverage.
