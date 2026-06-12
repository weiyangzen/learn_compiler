# Research: sources/gcc/config/intdiv0.m4

## Purpose
`intdiv0.m4` determines whether integer division by zero raises `SIGFPE`, which affects low-level error-handling assumptions in gettext-era portability code.

## Important APIs/Data Structures
The macro `gt_INTDIV0` uses cached result `gt_cv_int_divbyzero_sigfpe` and defines `INTDIV0_RAISES_SIGFPE` when the host behavior is judged to signal. It requires `AC_PROG_CC` and `AC_CANONICAL_HOST`.

## Control Flow
The macro runs a small test program with `AC_TRY_RUN` that installs a `SIGFPE` handler and triggers division by zero. If execution is impossible due to cross-compiling, it falls back to host-pattern guesses, treating a curated list of targets as likely `yes` or `no`, then defines `INTDIV0_RAISES_SIGFPE` only for affirmative outcomes.

## Dependencies
This file depends on a functioning C compiler, signal semantics, and host triplet pattern matching for cross guesses. It is one of the few listed files that encodes runtime behavior rather than only compile/link capabilities.

## Integration Points
Consumers use the resulting define to conditionally compile integer-division fallback logic or signal-aware error paths in portability layers.

## Risks
Division-by-zero behavior is compiler-, optimization-, and architecture-sensitive, so cached or guessed results can drift from the actual runtime environment. Cross-compilation paths are particularly heuristic.

## Test/Build Signals
The relevant configure line is `checking whether integer division by zero raises SIGFPE`. A `guessing yes|no` result in cross builds is weaker evidence than a native runtime success.
