# Research: sources/gcc/gcc/config/ia64/ia64-c.cc

## Purpose
This file implements IA-64 C-family target-side handling for HP-UX `#pragma builtin`, with special logic to rename selected math-library calls to errno-setting HP-UX variants when compiling in strict C89 mode.

## Important APIs/Data Structures
- Entry point: `ia64_hpux_handle_builtin_pragma(cpp_reader *)`.
- Helper: `ia64_hpux_add_pragma_builtin(tree func)`.
- Data structure: `c89_mathlib_names`, a two-string mapping from user-visible function name to HP-UX C89-specific library symbol such as `sqrt -> _Sqrt_e#`.
- Important external helpers are `pragma_lex`, `warning`, `IDENTIFIER_POINTER`, `get_identifier`, and `add_to_renaming_pragma_list`.

## Control Flow
`ia64_hpux_handle_builtin_pragma()` tokenizes `#pragma builtin` as a comma-separated list of names, dispatches each identifier to `ia64_hpux_add_pragma_builtin()`, and warns on malformed trailing tokens. The helper only acts when `flag_iso` is enabled and `flag_isoc94` is not; it then linearly scans the math-name table and registers a renaming pragma for matches.

## Dependencies
It depends on C-family frontend headers such as `c-common.h` and `c-pragma.h`, on GCC tree/stringpool utilities, and on HP-UX target policy that expects the registered pragma from `hpux.h`.

## Integration Points
`hpux.h` installs this file's handler through `REGISTER_TARGET_PRAGMAS()`. The resulting renaming affects how the frontend resolves math builtins and external declarations under strict-ISO compilation on HP-UX IA-64.

## Risks
The name table is long and manually maintained, so omissions or spelling drift change library-call semantics silently. The linear search is acceptable at this scale, but the real risk is policy drift: if HP-UX libc naming or strict-C rules change, this file's hardcoded remapping becomes stale.

## Test/Build Signals
Good signals are successful registration of `#pragma builtin`, correct warnings for malformed pragmas, and correct symbol renaming for strict C89 builds on HP-UX. No local automated test is embedded in the file, and behavior is mostly observable through frontend symbol resolution and generated calls.
