# Research: sources/gcc/gcc/read-md.cc

## Purpose
`read-md.cc` implements GCC’s machine-description (`.md`) reader. It handles low-level file scanning, whitespace/comment skipping, strings and names, top-level directives like `include`, `define_constants`, and enum definitions, source-location tracking for generated output, and command-line style orchestration for reading one or more `.md` files. The same file is compiled for generator tools and, in a reduced mode, for compiler-side RTL frontend usage.

## Important APIs/Data Structures
- Global state:
  - `md_reader *md_reader_ptr`: singleton active reader used by helper free functions.
  - `void (*include_callback)(const char *)`: optional hook for dependency tracking.
  - `int have_error`: compiler-side error flag when not building as `GENERATOR_FILE`.
- Hash helpers:
  - `leading_string_hash`, `leading_string_eq_p`
  - internal pointer hash/equality helpers for source-location tables
- Source-location APIs:
  - `set_md_ptr_loc`, `get_md_ptr_loc`, `copy_md_ptr_loc`
  - `fprint_md_ptr_loc`, `print_md_ptr_loc`
  - `join_c_conditions`, `fprint_c_condition`, `print_c_condition`
- Diagnostics:
  - `message_at`, `error_at`, `fatal_at`, `fatal_with_file_and_line`, `fatal_expected_char`
- Scanner/parser primitives:
  - `read_skip_spaces`, `read_char`, `unread_char`, `peek_char`
  - `read_name`, `read_name_or_nil`, `read_escape`
  - `read_quoted_string`, `read_braced_string`, `read_string`
  - `read_skip_construct`, `require_char`, `require_char_ws`, `require_word_ws`
- Constants and enums:
  - internal `add_constant`, `md_decimal_string`
  - `handle_constants`, `traverse_md_constants`
  - `handle_enum`, `lookup_enum_type`, `traverse_enum_types`
- File orchestration:
  - constructor/destructor
  - `handle_include`, `handle_file`, `handle_toplevel_file`
  - `add_include_path`, `read_md_files`, `read_file`, `read_file_fragment`
  - `noop_reader::handle_unknown_directive`

## Control Flow
- Construction initializes obstacks, hash tables, include-path bookkeeping, overload state, and the global singleton pointer.
- Top-level reads come through one of:
  - `read_md_files` for generator-style command-line processing
  - `read_file`
  - `read_file_fragment`
- `handle_toplevel_file` sets `m_toplevel_fname` and `m_base_dir`, then delegates to `handle_file`.
- `handle_file` is the main loop:
  - reset line/column state
  - repeatedly skip whitespace/comments, require an opening `(`
  - read a directive name
  - dispatch known directives: `define_constants`, `define_enum`, `define_c_enum`, `include`
  - otherwise call the virtual `handle_unknown_directive`
  - require the closing `)`
- `handle_include` resolves paths through `-I` include directories, then the top-level base directory, swaps the active file/position state, recursively processes the included file, and restores the previous cursor after return.
- The scanner layer maintains exact line/column tracking in `read_char` and `unread_char`, including special handling for fragment filtering and single-line pushback.
- Name reading performs recursive constant expansion by repeatedly looking up `md_constant` definitions until no further substitution applies.
- String reading supports quoted and braced forms, escape sequences, optional surrounding parentheses, `(nil)`, and location association for the resulting string buffers.
- Enum processing builds `enum_type` and `enum_value` structures and also registers symbolic names as md constants.

## Dependencies
- Conditional build setup via `bconfig.h` for generators and `config.h` for compiler builds.
- GCC support libraries: `system.h`, `coretypes.h`, `statistics.h`, `vec.h`, `obstack.h`, hash tables, allocation helpers like `XNEW`, and path/string helpers like `concat`, `lbasename`, `xstrdup`.
- The declarations in `read-md.h`, including `file_location`, enum structures, and `md_reader`.
- In generator builds, `errors.h` and command-line error helpers are used.

## Integration Points
- Generator programs use this reader to consume `.md` inputs and then extend parsing via subclasses such as `rtx_reader` defined elsewhere.
- `include_callback` allows external dependency-file generation whenever an include is processed.
- Source-location association methods let later code generators emit `#line` directives that map generated C/C++ back to `.md` source locations.
- Constant/enum tables provide shared symbol expansion and lookup services to later RTL parsing and code generation stages.
- `noop_reader` gives tools that only need the common directive handling a minimal subclass that skips unknown forms.

## Risks
- Parsing is stateful and singleton-based; concurrent use is not supported.
- Error handling is mixed: some paths set `have_error`, others call `exit(1)` immediately. Consumers must understand which failures are recoverable.
- Include resolution depends on search-path order and top-level base-directory calculation; path bugs can quietly redirect parsing to wrong files.
- Constant expansion repeatedly substitutes until no definition remains. Cyclic or pathological definitions would be risky if not prevented upstream.
- Manual line/column maintenance and `ungetc`-based pushback are easy places for off-by-one bugs, especially with fragment filtering.
- The file is dual-purpose (`GENERATOR_FILE` vs compiler build), so changes must preserve both build modes.

## Test/Build Signals
- No file-local tests are embedded here.
- Strong build signals come from generator-tool compilation and the compiler-side RTL frontend compilation because the file is used in both modes.
- Runtime signals include successful parsing of machine description files, correct include dependency emission, and location-accurate diagnostics.
- Assertion-style failures are less prominent here than explicit fatal diagnostics, so regression coverage likely comes from generator and backend tests that exercise `.md` parsing.
