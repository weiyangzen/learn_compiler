# Research: sources/gcc/fixincludes/fixlib.c

## Purpose
`fixlib.c` collects reusable utility functions for `fixincludes`: file loading, regex compilation, machine-name test support, shell quoting for generated commands, and MinGW-specific shell execution normalization.

## Important APIs/Data Structures
- `load_file_data(FILE *fp)`: reads a whole text stream into a heap buffer.
- `compile_re(pat, re, match, e1, e2)`: compiles an extended/newline-aware regex or aborts with context.
- `mn_get_regexps(...)`: lazy compiler/accessor for machine-name test regexes.
- Optional helpers:
  `is_cxx_header`
  `skip_quote`
  `make_raw_shell_str`
  `fix_path_separators`
  `system_with_shell`
- Static machine-name regex state:
  `mn_label_re`
  `mn_name_re`
  `mn_compiled`

## Control Flow
1. `load_file_data` grows a buffer in chunks while reading until EOF, handling read errors explicitly.
2. `compile_re` selects regex flags based on whether match positions are needed and aborts on compile errors.
3. `mn_get_regexps` checks `MN_NAME_PAT`, then lazily compiles both the preprocessor-label regex and the forbidden-name regex once.
4. `make_raw_shell_str` single-quotes arbitrary arguments for shell command construction.
5. On MinGW, `system_with_shell` rewrites multiline shell fragments into a quoted `SHELL -c` command, escaping embedded special characters.

## Dependencies
- Includes `fixlib.h`.
- Uses `xregex`, libiberty allocation macros, `regerror`, `fread`, `feof`, `ferror`, `errno`, `strchr`, and optional platform APIs on MinGW.
- `is_cxx_header` depends on compile-time feature symbols such as `IS_CXX_HEADER_NEEDED`.

## Integration Points
- `fixincl.c` relies on `compile_re`, `load_file_data`, `mn_get_regexps`, and `system_with_shell`.
- `fixtests.c::machine_name_test` depends directly on `mn_get_regexps`.
- `fixincl.c::start_fixer` and `fix_with_system` use `make_raw_shell_str` when building shell command lines.

## Risks
- Many helpers assume text input without embedded NUL bytes.
- Regex compilation failures are fatal and stop the whole run early by design.
- MinGW command rewriting is subtle; quote-state bugs there would selectively break Windows behavior.

## Test/Build Signals
- `fixincl -v` validates regex compilation through `run_compiles`.
- Real fix runs exercise file loading, shell quoting, and machine-name tests.
- MinGW-specific shell behavior is a platform-specific build/runtime signal that only appears under Windows-targeted execution paths.
