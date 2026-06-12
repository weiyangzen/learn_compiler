# Research: sources/gcc/config/override.m4

## Purpose
`override.m4` backports selected Autoconf fixes and enforces that GCC is regenerated with the exact supported Autoconf version.

## Important APIs/Data Structures
The file defines helper shims like `m4_copy_force` and `m4_rename_force`, rewraps `AC_PREREQ` to ensure the file is loaded, defines `_GCC_AUTOCONF_VERSION_CHECK`, overrides `AC_INIT` to invoke that check, patches `_AC_CHECK_DECL_BODY` and `_AC_CHECK_DECLS` for older Autoconf, and redefines `AC_PROG_LEX` behavior for missing/flex wrappers.

## Control Flow
When loaded under modern m4-aware Autoconf, the file first installs missing macro utilities, then records the required version (default `2.69`) and causes `AC_INIT` expansion to fatal if `m4_PACKAGE_VERSION` differs. It also rejects buggy M4 versions and conditionally injects backports for specific Autoconf releases, including a cross-compile fix for 2.64, declaration-check improvements before 2.66, and a safer `AC_PROG_LEX` path when `LEX` points at `missing`.

## Dependencies
This file depends on Autoconf internals and exact macro names, not just public interfaces. It assumes regeneration happens with GNU M4 and the expected Autoconf package metadata available.

## Integration Points
Every configure regeneration in the GCC tree effectively passes through this file. It stabilizes macro semantics across the entire project without requiring every `configure.ac` to inline the same compatibility code.

## Risks
Because it overrides internal macros, this file is tightly coupled to Autoconf implementation details. Moving to a new Autoconf release requires auditing these overrides carefully to avoid double-patching or breaking generation.

## Test/Build Signals
The strongest signal is an immediate `m4_fatal` if the wrong Autoconf version or an old M4 is used. More subtle signals include corrected `AC_CHECK_DECL` behavior and fewer failures when `LEX` is resolved through the `missing` wrapper.
