# Research: sources/ccache/src/third_party/win32-compat/win32/getopt.c

## Purpose
This file is a Windows-friendly getopt implementation adapted from GNU/FSF code so MSVC builds can parse short options, long options, and `POSIXLY_CORRECT` behavior without relying on a native POSIX libc.

## Important APIs/Data Structures
- Global parser state mirrors standard getopt state: `optind`, `opterr`, `optopt`, plus `optarg_a`/`optarg_w`.
- `_getopt_data_a` and the corresponding wide-character state structure hold per-parser state such as `__nextchar`, ordering mode, and non-option spans.
- `exchange_a` permutes argv segments in `PERMUTE` mode so non-options can move behind options.
- `_getopt_initialize_a` interprets leading `+`/`-` in the optstring and the `POSIXLY_CORRECT` environment variable.
- `_getopt_internal_r_a` performs the real parsing for ANSI long and short options. The wide-character side mirrors the same structure for Unicode builds.

## Control Flow
The parser initializes state on first call, determines ordering mode, then repeatedly scans argv. It optionally permutes non-options, handles `--` termination, identifies long-option candidates, resolves exact versus ambiguous matches, consumes required or optional arguments, and returns GNU-style result codes such as option values, `?`, `:`, `1`, or `-1`. The ANSI and Unicode implementations are parallel, allowing the header to alias one or the other depending on `_UNICODE`.

## Dependencies
The file uses the local `getopt.h` declaration header plus standard C headers such as `<stdlib.h>`, `<stdio.h>`, and `<malloc.h>`. It relies on Microsoft CRT behavior and Windows build environments rather than ccache-specific code.

## Integration Points
It plugs into MSVC builds through the `win32_compat` library and the public aliases in `getopt.h`, giving ccache or related helper code a familiar getopt API on Windows. The `STATIC_GETOPT` compile definition from CMake affects whether the symbols are treated as static-library exports or DLL imports.

## Risks
This is a large borrowed parser with duplicated ANSI and Unicode logic, so maintenance changes are easy to desynchronize. It mutates argv ordering in `PERMUTE` mode, which is standard GNU behavior but can surprise callers. Static/global state also means the API is not inherently thread-safe, and ambiguous long-option handling or Unicode edge cases may diverge from other getopt implementations.

## Test/Build Signals
The build signal is successful MSVC compilation of `win32_compat` when `STATIC_GETOPT` is defined. There is no direct test file in the listed set for this implementation, so validation appears mostly indirect through Windows builds and any command-line functionality that depends on getopt.
