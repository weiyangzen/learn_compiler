# Research: sources/cmake/Source/kwsys/System.c

## Purpose
This file currently provides Unix-style command-line parsing for kwsys. It turns a shell-like command string into a heap-allocated `argv` array suitable for process-launch code, primarily to support the Unix `kwsysProcess` verbatim-command mode.

## Important APIs/data structures
- Public API: `char** kwsysSystem_Parse_CommandForUnix(char const* command, int flags)`
- Internal helpers:
  - `kwsysSystem__AppendByte`: dynamically grows the current token buffer and appends one byte.
  - `kwsysSystem__AppendArgument`: NUL-terminates the current token, grows the pointer array, allocates a copy, and resets the token buffer.
  - `kwsysSystem__ParseUnixCommand`: actual parser.
- No public structs; parsing works through temporary local pointer and byte buffers that may spill to heap allocations.

## Control flow
`kwsysSystem_Parse_CommandForUnix` validates that `flags == 0` and otherwise returns `0`, showing the API is intentionally narrow today. It then delegates to `kwsysSystem__ParseUnixCommand`.

The internal parser maintains:
- a growable array of argument pointers
- a growable byte buffer for the current argument
- four state flags: `in_argument`, `in_escape`, `in_single`, `in_double`

It scans the input one byte at a time and approximates basic Unix shell tokenization:
- backslash enables one-character escaping
- single quotes preserve all characters until the next single quote, unless inside double quotes
- double quotes preserve all characters until the next double quote, unless inside single quotes
- unquoted whitespace terminates the current argument
- quoted whitespace is appended into the current argument

When an argument ends, `kwsysSystem__AppendArgument` copies it into its own heap allocation and appends that pointer to the argument vector. After parsing, the function allocates the final `char**` array, copies the collected pointers, appends a null terminator, frees any temporary expanded buffers, and on failure frees already allocated arguments before returning `0`.

## Dependencies
- kwsys headers: `String.h`, `System.h`, `kwsysPrivate.h`.
- Standard C headers: `stddef.h`, `stdlib.h`, `string.h`, `stdio.h`.
- Uses `kwsysString_isspace` from `String.c` to get ASCII-stable whitespace classification.

## Integration points
- `ProcessUNIX.c` calls `kwsysSystem_Parse_CommandForUnix` when `kwsysProcess_Option_Verbatim` is enabled, so this parser directly affects how “verbatim” Unix command strings are turned into `execvp` argument vectors.
- The function returns heap-owned strings and vector storage; callers are responsible for freeing each argument and then the array, which `ProcessUNIX.c` does in `SetCommand`.
- The public `flags` parameter exists for API growth, but the implementation currently rejects all nonzero values.

## Risks
- This is only a shell-like parser, not a full POSIX shell. It does not implement variable expansion, command substitution, globbing, or all backslash/quote edge cases users may expect from `/bin/sh`.
- Unmatched quotes are not diagnosed explicitly in this file; the parser will continue treating the rest of the string as part of the current argument, which may or may not match caller expectations.
- Memory management is manual across two growable temporary buffers plus per-argument allocations, so future modifications need to preserve the current cleanup paths carefully.

## Test/build signals
- The use of small stack-local bootstrap buffers (`1024` bytes, `32` args) with heap growth paths indicates the code is optimized for common short commands but intended to scale.
- The parser is likely exercised indirectly through `kwsysProcess` verbatim mode rather than through standalone tests in this file.
- The currently unused `flags` parameter and explicit validation are a signal that the API surface is intentionally constrained and future option additions would require corresponding parser changes.
