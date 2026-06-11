# Research: sources/binutils-gdb/gdb/config/djgpp/config.sed

Source group: `group-000291-debb4a167d91`
Grouped report: `Docs/researches/groups/group-000291-debb4a167d91_research.md`

## `sources/binutils-gdb/gdb/config/djgpp/config.sed`
Purpose: sed script that rewrites generated configure scripts and Makefile substitutions for DJGPP/DOS constraints.

Important symbols/configuration:
- Renames files for 8.3 compliance: `gdb.c++ -> gdb.cxx`, `config.h.in -> config.h-in`, `.gdbinit -> gdb.ini`, `.info* -> .inf*`.
- Replaces symlinks with copies: `ln -s -> cp -p`.
- Forces `PATH_SEPARATOR=';'`.
- Rewrites path separators and temp-file suffixes in Makefiles.
- Injects cache results for `langinfo`/`CODESET` support and prevents `config.status` sed splitting.

Dependencies and integration:
- Consumed by `djconfig.sh` to rewrite `configure` scripts before running them.
- Assumes autoconf-generated shell/configure structure and specific text patterns.

Integration role:
- Compatibility shim translating upstream Unix-oriented build logic into DOS-friendly behavior.

Risks:
- Fragile text-patching approach: depends on exact configure/generated-script shapes.
- Sed commands are order-sensitive; comments explicitly warn that some substitutions can loop without `t`.
- Broad regexes for filenames and paths may be hard to maintain as upstream configure output evolves.

Study notes:
- This file is not generic config data; it is an invasive post-processing layer for generated build artifacts.
