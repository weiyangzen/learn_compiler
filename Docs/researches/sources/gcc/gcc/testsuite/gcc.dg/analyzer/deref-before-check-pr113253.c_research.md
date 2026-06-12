# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/deref-before-check-pr113253.c

## Purpose
This file is a GCC analyzer testsuite input focused on deref-before-check warnings and suppression of false positives in reordered or macro-heavy code. It encodes the scenario through `EMACS_INT`, `PSEUDOVECTORP`, `make_lisp_symbol`, `builtin_lisp_symbol`, `_Bool`, `MARKERP`, plus 6 more function(s). The expected signal is expressed through diagnostics such as `"Wanalyzer-deref-before-check"`.

## Important APIs/Data Structures
Defined functions: `EMACS_INT`, `PSEUDOVECTORP`, `make_lisp_symbol`, `builtin_lisp_symbol`, `_Bool`, `MARKERP`, `XMARKER`, `XBUFFER`, `BUFFER_LIVE_P`, `decode_buffer`, `live_buffer`, `set_marker_internal`. Named data structures/types: `struct Lisp_X`, `enum Lisp_Type`, `struct Lisp_Symbol`, `union vectorlike_header`, `enum pvec_type`, `enum More_Lisp_Bits`, `struct thread_state`, `struct buffer`, `struct Lisp_Marker`, `typedef ptrdiff_t`, `typedef uintptr_t`, `typedef EMACS_INT`, and 3 more. Notable called APIs/builtins: `XLP`, `XLI`, `BASE_EQ`, `unchain_marker`, `NILP`.

## Control Flow
The scenario is split across 12 defined functions, led by `EMACS_INT`, `PSEUDOVECTORP`, `make_lisp_symbol`, `builtin_lisp_symbol`, `_Bool`, `MARKERP`, `XMARKER`, `XBUFFER`, plus 4 more helpers. Control flow uses 1 `if` construct to force distinct analyzer states.

## Dependencies
Build behavior depends on explicit options: `"-O2 -g"`.

## Integration Points
DejaGnu expectations are attached inline through `dg-bogus` directives.

## Risks
`dg-bogus` expectations mean over-reporting is a first-class failure mode.

## Test/Build Signals
dg-additional-options: `"-O2 -g"`. dg-bogus: `"Wanalyzer-deref-before-check"`.
