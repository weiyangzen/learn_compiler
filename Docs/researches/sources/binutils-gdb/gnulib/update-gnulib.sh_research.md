# Research: sources/binutils-gdb/gnulib/update-gnulib.sh

Source group: `group-000428-b527c3947598`
Grouped report: `Docs/researches/groups/group-000428-b527c3947598_research.md`

## `sources/binutils-gdb/gnulib/update-gnulib.sh`
Purpose: maintainer script to refresh the in-tree gnulib import for GDB/binutils-gdb, pinned to a specific gnulib commit and autotools versions. It validates environment, runs `gnulib-tool --import`, applies local patches, and regenerates build files.

Important symbols/configuration: `IMPORTED_GNULIB_MODULES`, `GNULIB_COMMIT_SHA1`, `AUTOCONF_VERSION`, `AUTOMAKE_VERSION`, `ACLOCAL_VERSION`, plus `apply_patches`. Imported modules include `wchar` and `wctype-h`, matching this subset.

Dependencies/integration: requires a checked-out gnulib repo, `git`, `autoconf`, `automake`, `aclocal`, `patch`, and the local `patches/0001-use-windows-stat` and `patches/0002-no-solaris-_gl_attribute_dealloc`. It assumes execution from `gdb/gnulib`.

Risks: hard-pinned tool versions make the process reproducible but brittle. Uses backticks and direct shell commands without strong quoting in some spots, so it is maintainer-oriented rather than defensive general-purpose scripting.

Study notes: this file explains provenance for many `gnulib/import/*` files and why local edits should be treated as patch overlays, not ad hoc manual changes.
