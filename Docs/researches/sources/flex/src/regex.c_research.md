# Research: sources/flex/src/regex.c

## Purpose
This file wraps POSIX regex functionality for the few regular-expression tasks flex performs internally, especially matching and parsing backend trace-line formats. It centralizes compilation, match extraction, and error reporting for those internal regex uses.

## Important APIs/Data Structures
- Global compiled regex:
  - `regex_t regex_linedir`
- Initialization and compilation:
  - `flex_init_regex`
  - `flex_regcomp`
- Match utilities:
  - `regmatch_dup`
  - `regmatch_cpy`
  - `regmatch_len`
  - `regmatch_strtol`
  - `regmatch_empty`

## Control Flow
1. Backend selection code calls `flex_init_regex()` with a backend-provided line-directive regexp.
2. `flex_init_regex()` conditionally compiles the regexp into the global `regex_linedir`.
3. If compilation fails, `flex_regcomp()` expands the POSIX error string and terminates via `flexfatal()`.
4. Match helper functions convert `regmatch_t` slices into owned strings, stack buffers, lengths, or integers for downstream parsing.

## Dependencies
- Includes `flexdef.h`.
- Relies on libc/POSIX regex APIs via declarations included through the project headers.
- Used by backend/skeleton configuration logic in `skeletons.c` and likely by trace-line consumers elsewhere in the generator.

## Integration Points
- Bridges skeleton-declared properties into executable matching logic by compiling the backend-specific trace regexp.
- Provides a small compatibility layer so the rest of the codebase does not need to manage `regcomp` error formatting or `regmatch_t` slicing manually.

## Risks
- Uses one global compiled regex object, so multiple independent backend configurations in one process would overwrite shared state.
- `regmatch_strtol()` uses a fixed local buffer for short matches and heap allocation for long matches; boundary or termination mistakes would affect parsing of matched numeric groups.
- Failures are fatal rather than recoverable, which is acceptable for generator startup but limits graceful degradation.

## Test/Build Signals
- Backend-selection and trace-line features are the main runtime signals for this file.
- The code is small and utility-oriented, so failures would likely appear as startup errors for non-default backends or incorrect trace parsing rather than general scanner-generation breakage.
