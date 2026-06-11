# Research: sources/binutils-gdb/readline/configure.ac

Source group: `group-000585-a612db42dca1`
Grouped report: `Docs/researches/groups/group-000585-a612db42dca1_research.md`

## `sources/binutils-gdb/readline/configure.ac`
Purpose: minimal Autoconf source for the wrapper directory around the actual readline library. It defines a thin configure layer that emits one `Makefile` and delegates real configuration to the nested `readline` directory.

Important symbols/configuration: `AC_INIT([readline], [UNUSED-VERSION])`; `AC_CONFIG_SRCDIR([readline/readline.c])` for source-root validation; `AC_CONFIG_AUX_DIR(..)` shares helper scripts with the parent; `AC_CONFIG_MACRO_DIRS([../config])` points Autoconf at extra macro directories; `AM_INIT_AUTOMAKE([no-define no-dist foreign])` disables package define emission and distribution defaults; `AM_MAINTAINER_MODE`; `AC_CONFIG_SUBDIRS([readline])`; `AC_CONFIG_FILES([Makefile])`; `AC_OUTPUT`.

Dependencies: depends on Autoconf/Automake and on helper scripts/macros from the parent directory and `../config`. The actual library feature probes live elsewhere, not in this file.

Integration role: source of truth for the generated wrapper `configure`. It exists so the outer binutils-gdb build can treat readline as a subpackage while preserving its own nested build system.

Risks: version is intentionally fake (`UNUSED-VERSION`), so downstream tooling must not treat this wrapper as authoritative package metadata; because the file is intentionally sparse, adding real feature checks here would duplicate or conflict with the nested readline configure logic.

Study notes: this file is important mostly as provenance for the generated `configure`; if behavior changes are needed at the wrapper level, this is the file to edit and regenerate from.
