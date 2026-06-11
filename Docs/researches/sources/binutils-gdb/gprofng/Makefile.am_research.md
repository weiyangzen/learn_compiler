# Research: sources/binutils-gdb/gprofng/Makefile.am

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprofng/Makefile.am`
Purpose: top-level automake file for the newer `gprofng` subtree.

Important configuration: conditionally includes `libcollector`, `src`, `gp-display-html`, and docs; sets up DejaGNU-based `check-small`, `check-extra`, `check-install`; exports `jdk_inc`, pthread/link flags, and `GPROFNG_*` settings through `AM_MAKEFLAGS`.

Dependencies/integration: separate build/test system from classic `gprof`, but still tied to binutils top-level config and `bfd/development.sh` for `development.exp`.

Risks/study notes: test execution depends on `runtest`/Tcl availability (`TCL_TRY`) and external Java/toolchain settings.
