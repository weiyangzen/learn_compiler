# Research: sources/distcc/src/argutil.c

## Purpose
`argutil.c` provides the low-level ownership and inspection utilities for distcc's malloc-managed `argv[]` arrays.

## Important APIs/Data Structures
- `dcc_argv_search(...)`: exact-argument search.
- `dcc_argv_startswith(...)`: prefix search for option families such as `--target`.
- `dcc_argv_len(...)`: counts entries until the terminating `NULL`.
- `dcc_copy_argv(...)`: deep-copies an argument vector and reserves extra trailing slots.
- `dcc_free_argv(...)`: frees both the strings and the outer array when ownership rules are satisfied.
- `dcc_argv_tostr(...)`: converts an argument vector into a debug-friendly printable string.

## Control Flow
Each helper is linear over the array. `dcc_copy_argv()` allocates the outer array first, then duplicates each element and unwinds partial work on failure. `dcc_argv_tostr()` performs a sizing pass and then a formatting pass with lightweight quoting for whitespace and shell-significant characters.

## Dependencies
The file depends on distcc's logging and exit-code infrastructure plus standard C allocation and string routines.

## Integration Points
These helpers underpin `arg.c`, `compile.c`, `distcc.c`, and other client-side code that rewrites command lines before local preprocessing or remote execution.

## Risks
The ownership model is strict: `dcc_free_argv()` is only safe when both the array and every element are individually heap allocated. Violating that convention would corrupt memory. `dcc_argv_tostr()` intentionally does not produce shell-safe quoting, so its output is for diagnostics only.

## Test/Build Signals
Good test signals are round-trip checks on copy/free behavior, prefix searches, and debug-string formatting for arguments containing spaces or quotes. Build-time signal is mainly clean compilation without ownership-related warnings.
