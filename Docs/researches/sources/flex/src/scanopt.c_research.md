# Research: sources/flex/src/scanopt.c

## Purpose
This file implements a reusable command-line option scanner for flex. It parses short and long options, supports required and optional arguments, groups aliases, renders usage output, and returns caller-defined integer codes instead of directly mutating application state.

## Important APIs/Data Structures
- Public API:
  - `scanopt_init`
  - `scanopt`
  - `scanopt_usage`
  - `scanopt_destroy`
- Internal structures:
  - `struct _scanopt_t`
  - `struct _aux`
  - `struct usg_elem` for usage grouping
- Key internal helpers:
  - `matchlongopt`
  - `find_opt`
  - `scanopt_err`
  - accessor wrappers `NAME`, `PRINTLEN`, `RVAL`, `FLAGS`, `DESC`

## Control Flow
1. `scanopt_init()` counts entries in the caller-supplied option table, allocates auxiliary metadata, and classifies each option as short/long plus no-arg/required/optional.
2. `scanopt()` walks `argv` incrementally, supporting `--long`, `--long=value`, short-option runs like `-xyz`, and end-of-options `--`.
3. `find_opt()` resolves the current token to one table entry, including prefix matching for long options and ambiguity detection.
4. On error, `scanopt_err()` formats the appropriate diagnostic unless the scanner was initialized with `SCANOPT_NO_ERR_MSG`.
5. `scanopt_usage()` groups aliases by return value and prints a formatted help table with simple column wrapping.
6. `scanopt_destroy()` frees the scanner and its derived metadata.

## Dependencies
- Includes `flexdef.h` and `scanopt.h`.
- Optionally uses `<ncurses.h>` support exposed through the header to query terminal width.
- Consumed by `main.c` with the option table from `options.c`.

## Integration Points
- `options.c` provides the declarative option table; this file provides the parsing engine.
- `main.c` depends on the returned positive `OPT_*` values to drive actual configuration changes.
- The implementation is generic enough that other tools in the tree could reuse it if they adopt the same `optspec_t` contract.

## Risks
- Prefix matching for long options can create user-visible ambiguity changes when new option names are added.
- The scanner maintains internal `index` and `subscript` cursors, so edge cases around grouped short options and attached arguments are sensitive to off-by-one mistakes.
- `scanopt_usage()` is relatively elaborate for a helper library and could drift from actual parser behavior if future option syntax grows more complex.

## Test/Build Signals
- Any CLI invocation of `flex` exercises this file.
- `--help` is the direct smoke test for usage formatting and alias grouping.
- Tests that mix short aliases, long forms, attached arguments, and optional arguments are the best regression coverage for this parser.
