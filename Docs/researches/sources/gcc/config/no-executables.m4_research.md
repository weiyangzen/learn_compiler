# Research: sources/gcc/config/no-executables.m4

## Purpose
`no-executables.m4` supports configure environments where executables cannot be produced or run, by weakening later Autoconf link probes and providing a safer compile-or-link helper.

## Important APIs/Data Structures
The file defines `GCC_NO_EXECUTABLES` via `AC_DEFUN_ONCE` and `GCC_TRY_COMPILE_OR_LINK`. It rewrites `AC_LINK_IFELSE` through m4 indirection so later link checks degrade gracefully.

## Control Flow
`GCC_NO_EXECUTABLES` must run before `AC_LINK_IFELSE`; it asserts that ordering with `AC_BEFORE`, then redefines `AC_LINK_IFELSE` to behave compatibly in no-executable contexts. `GCC_TRY_COMPILE_OR_LINK` uses `AC_TRY_COMPILE` when no executables are allowed and falls back to `AC_TRY_LINK` otherwise.

## Dependencies
This file depends on intimate knowledge of Autoconf internal macro expansion order, which is why it uses one-shot definition and macro rebinding instead of ordinary shell checks.

## Integration Points
Cross or bootstrap configure flows that cannot run host executables can invoke this macro early to keep later feature checks from failing for the wrong reason.

## Risks
Overriding `AC_LINK_IFELSE` is powerful but fragile. If called too late, some checks will already have baked in executable assumptions; if called too broadly, legitimate link failures can be masked as compile-only success.

## Test/Build Signals
There may be little visible configure chatter, so ordering is the main signal. Later configure probes unexpectedly succeeding without real linking are a sign this compatibility mode is active.
