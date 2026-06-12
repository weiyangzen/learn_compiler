# Research: sources/gcc/gcc/testsuite/gcc.dg/format/gcc_diag-1.c

## Purpose
This `gcc.dg/format` regression targets GCC internal diagnostic format attributes. The file is a compile-only diagnostic matrix designed to keep GCC's format parser, attribute handling, and caret rendering stable across front-end changes.

## Important APIs/Data Structures
Extern or forward-declared APIs: `diag`, `tdiag`, `cdiag`, `cxxdiag`, `dump`, `printf`. Important types or aliases: `location_s`, `tree_node`, `__gcc_host_wide_int__`, `tree`. Key preprocessor definitions: `ATTRIBUTE_DIAG`. Included headers: `"format.h"`.

## Control Flow
Execution consists of dense calls through GCC-internal diagnostic shims such as none. Each block perturbs one part of the internal format language, relying on expected warnings rather than runtime behavior to prove whether quoting, coloring, tree operands, or custom conversions were accepted.

## Dependencies
The file depends on the GCC DejaGnu testsuite harness to honor inline `dg-*` directives. Important build flags: `"-Wformat -Wno-format-diag"`. Direct source dependencies include `"format.h"`. Most C format tests rely on the local `format.h` shim instead of system headers so type widths and attribute spellings stay deterministic.

## Integration Points
These files bridge user-facing `format` diagnostics with GCC's internal diagnostic attribute families, covering the same machinery that compiler source files use for `%D`, `%T`, quoting, and color directives.

## Risks
The biggest maintenance risk is diagnostic drift: wording, column numbers, or recovery timing can change even when the underlying semantic rule stays correct. Format tests span many language modes and extension dialects; new standards support or libc-compatibility changes can invalidate old assumptions in subtle ways.

## Test/Build Signals
`dg-do` requests `compile`. Expected warnings: 117 `dg-warning` checks. Build configuration of interest: `"-Wformat -Wno-format-diag"`.
