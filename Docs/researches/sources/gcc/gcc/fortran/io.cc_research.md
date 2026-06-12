# Research: sources/gcc/gcc/fortran/io.cc

## Purpose

`io.cc` is the GNU Fortran front-end's parser and semantic checker for Fortran I/O statements. It covers `FORMAT`, `OPEN`, `CLOSE`, `BACKSPACE`, `REWIND`, `ENDFILE`, `FLUSH`, `READ`, `WRITE`, `PRINT`, `INQUIRE`, and `WAIT`, turning parsed syntax into frontend IR nodes (`gfc_code`, `gfc_dt`, `gfc_open`, `gfc_inquire`, etc.) and enforcing many of the Fortran standard's statement-level constraints before lowering.

## Important APIs and Data Structures

- `io_tag`: compact descriptor for a statement keyword, the syntax fragment to match, the expression pattern, and the required base type. The large static table of `tag_*` values drives most tag parsing and resolution.
- `gfc_dt *current_dt`: global parse-time pointer used while building transfer lists so `EXEC_TRANSFER` nodes can refer back to the active data-transfer descriptor.
- FORMAT parser state:
  - `format_string`, `format_string_pos`, `format_length`, `format_locus`
  - `saved_token`, `mode`, `error_element`
  - `enum format_token`
  These support a dedicated lexer/parser for FORMAT strings independent of general statement parsing.
- Tag matching helpers:
  - `match_etag`, `match_vtag`, `match_out_tag`, `match_ltag`
  - `match_dec_etag`, `match_dec_vtag`, `match_dec_ftag`
  These centralize duplicate detection, variable-definition checks, PURE-procedure restrictions, and DEC-extension gating.
- Semantic resolution helpers:
  - `resolve_tag`
  - `resolve_tag_format`
  - `check_io_constraints`
  - `gfc_resolve_open`, `gfc_resolve_close`, `gfc_resolve_filepos`, `gfc_resolve_dt`, `gfc_resolve_inquire`, `gfc_resolve_wait`
- Parse entry points:
  - `gfc_match_format`
  - `gfc_match_open`, `gfc_match_close`
  - `gfc_match_endfile`, `gfc_match_backspace`, `gfc_match_rewind`, `gfc_match_flush`
  - `gfc_match_read`, `gfc_match_write`, `gfc_match_print`
  - `gfc_match_inquire`, `gfc_match_wait`
- I/O list builders:
  - `match_io_iterator`
  - `match_io_element`
  - `match_io_list`
  - `terminate_io`

## Control Flow

The file has two major pipelines.

First, FORMAT handling uses a dedicated mini-parser. `gfc_match_format` switches parser state to `MODE_FORMAT`, calls `check_format`, rewinds to the start locus, allocates a character expression for the exact format body, then reruns the format scanner in `MODE_COPY` to preserve the validated text. `check_format_string` reuses the same validator for constant format expressions attached to data-transfer statements.

Second, statement parsing follows a repeating pattern:

- A `gfc_match_*` routine allocates a statement-specific structure.
- Repeated tag parsing delegates to `match_*tag` helpers or to statement-specific element matchers such as `match_open_element`, `match_dt_element`, `match_inquire_element`, and `match_wait_element`.
- Data-transfer statements additionally parse unit/format/namelist selectors, then parse an I/O list into a chain of `EXEC_TRANSFER` or implied-do `EXEC_DO` nodes.
- On success, the matcher stores the result in `new_st` and often sets `new_st.block` for transfer chains.
- Later semantic resolution functions call `resolve_tag` on stored expressions and enforce cross-field constraints such as:
  - internal file restrictions
  - `ASYNCHRONOUS='YES'` requirements for `ID=`
  - mutual exclusion of `FILE` and `UNIT` in `INQUIRE`
  - prohibition of negative or special internal unit numbers in some contexts
  - PURE-procedure limitations
  - standard-version warnings via `gfc_notify_std`

The file also aggressively frees partially built structures on parse failure through `gfc_free_open`, `gfc_free_close`, `gfc_free_filepos`, `gfc_free_dt`, `gfc_free_inquire`, and `gfc_free_wait`.

## Dependencies

- Front-end infrastructure from included headers:
  - `gfortran.h` for core AST/types/options/helpers
  - `match.h` and `parse.h` for token-level statement parsing
  - `constructor.h` for array-constructor traversal during format normalization
  - GCC core headers such as `config.h`, `system.h`, `coretypes.h`, `options.h`
- Global parser state and diagnostics:
  - `gfc_current_locus`, `gfc_current_ns`, `gfc_state_stack`, `new_st`
  - warning/error emitters like `gfc_warning`, `gfc_error`, `gfc_syntax_error`
- Type and semantic utilities:
  - `gfc_resolve_expr`, `gfc_simplify_expr`, `gfc_reduce_init_expr`
  - `gfc_check_vardef_context`, `gfc_notify_std`, `gfc_reference_st_label`

## Integration Points

- This file is where Fortran I/O syntax becomes frontend IR. Downstream lowering clearly depends on the populated `gfc_code` operations such as `EXEC_TRANSFER`, `EXEC_DT_END`, `EXEC_INQUIRE`, `EXEC_WAIT`, and `EXEC_IOLENGTH`.
- The tag vocabulary mirrors runtime I/O capability. The presence of specifiers such as `CONVERT`, `ASYNCHRONOUS`, `ROUND`, `SIGN`, `DECIMAL`, `NEWUNIT`, `PENDING`, and DEC compatibility tags shows that this file is the front-end gatekeeper for runtime features.
- `ioparm.def` is an implicit contract partner: both files describe overlapping I/O specifier spaces, but here the contract appears as parser tags and semantic checks instead of runtime parameter layouts.
- The FORMAT validator is integrated with both labeled `FORMAT` statements and character expressions used as `FMT=` operands, ensuring one validation engine feeds multiple syntax forms.

## Risks

- The file is highly stateful. FORMAT parsing relies on mutable globals (`mode`, `saved_token`, `format_string`, `current_dt`), which makes reentrancy and maintenance error-prone.
- Much behavior is table-driven but only partially normalized. Adding a new specifier requires coordinated updates to static tags, matchers, semantic resolution, and likely runtime metadata elsewhere.
- Standard-compliance behavior is spread across parse-time checks, tag resolution, and cross-field constraint logic, making regressions easy when one path is updated without the others.
- There are explicit compatibility branches for DEC extensions and GNU extensions; those paths increase the test surface and can conflict with stricter standards modes.
- Error recovery is manual. Many paths allocate structures incrementally and rely on consistent cleanup calls; leaks or stale references are plausible if new branches are added incorrectly.

## Test and Build Signals

- The file contains many explicit diagnostics and `gfc_notify_std` calls, indicating expected coverage by parser/semantic regression tests over valid, invalid, extension-only, and standards-mode-specific I/O forms.
- Comments note that most 9.4 I/O constraints are enforced here, so front-end conformance tests for I/O statements should fail in this layer before code generation.
- The dedicated FORMAT lexer/parser, implied-do parsing, and PURE-procedure checks are obvious hot spots for parser tests.
- No standalone build harness is embedded here; confidence comes from successful frontend compilation and targeted gfortran testsuite coverage rather than isolated unit tests.
- I did not run a local build or tests for this report.
