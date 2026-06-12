# Research: sources/automake/m4/obsolete.m4

## Purpose
`obsolete.m4` preserves removed or deprecated Automake macro names so users get explicit migration diagnostics instead of opaque missing-macro failures.

## Important APIs/Data Structures
- Macros: `AM_CONFIG_HEADER`, `AM_PROG_CC_STDC`, `AM_C_PROTOTYPES`, and the alias `AU_DEFUN([fp_C_PROTOTYPES], ...)`.
- Behavior ranges from warning-and-forwarding to unconditional failure.

## Control Flow
- `AM_CONFIG_HEADER` warns that it is obsolete, then forwards to `AC_CONFIG_HEADERS`.
- `AM_PROG_CC_STDC` warns, invokes `AC_PROG_CC`, and copies `ac_cv_prog_cc_stdc` into `am_cv_prog_cc_stdc` for backward compatibility.
- `AM_C_PROTOTYPES` immediately `AC_FATAL`s because automatic de-ANSI-fication support has been removed.
- `fp_C_PROTOTYPES` is preserved as an `autoupdate`-style alias to the fatal macro.

## Dependencies
- Depends on core Autoconf macros and warning machinery.
- Exists entirely at M4 expansion time; no external tools are involved.
- Installed via `m4/local.mk`.

## Integration Points
- Provides a gentler migration path for old `configure.ac` files and autoupdate scenarios.
- Bridges legacy cache-variable expectations for `AM_PROG_CC_STDC`.
- Supports tooling that still traces or rewrites obsolete macro names.

## Risks
- Removing these compatibility shims would break old packages abruptly.
- Warning wording and forwarding targets are part of the user-migration contract.
- The fatal prototype macro intentionally blocks old behavior; softening that would reintroduce unsupported semantics.

## Test/Build Signals
- Configure-generation output should show clear obsolescence warnings when the macros are used.
- `AM_C_PROTOTYPES` should fail immediately and explicitly.
- Legacy projects using old macro names are the natural regression tests for this file.
