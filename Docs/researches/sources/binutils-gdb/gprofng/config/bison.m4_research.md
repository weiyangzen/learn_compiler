# Research: sources/binutils-gdb/gprofng/config/bison.m4

Source group: `group-000457-3ce2a02061c7`
Grouped report: `Docs/researches/groups/group-000457-3ce2a02061c7_research.md`

## `sources/binutils-gdb/gprofng/config/bison.m4`
Purpose: local Autoconf macro set for locating a sufficiently new GNU Bison and for establishing safer `YACC`/`YFLAGS` defaults than stock `AC_PROG_YACC`.

Important symbols/configuration:
- `gl_PROG_BISON([VARIABLE], [MIN_BISON_VERSION])`: finds `bison`, checks version via `%require` in a temporary grammar plus `--version` parsing, and substitutes `VARIABLE` with `bison` or `:`.
- `gl_BISON`: sets default `YACC='bison -o y.tab.c'` and declares `YACC`/`YFLAGS` as configurable environment variables with custom help text.
- Comments document two intended integration styles: direct Bison invocation for Bison-extension grammars, or optional `YFLAGS` honoring via `gl_BISON`.

Dependencies/integration:
- Consumed from `configure.ac` and `Makefile.am`; it is build-system infrastructure, not runtime code.
- Explicitly works around known Autoconf `AC_PROG_YACC` issues for newer toolchains.

Risks/study notes:
- Version parsing relies on the `GNU Bison` banner format and could mis-detect nonstandard outputs.
- On failure, the selected variable becomes `:`, so later build logic must treat that as “tool unavailable” rather than a usable compiler.
- The compile test uses a tiny generated grammar with `%require`, so the real compatibility gate is Bison’s parser-skeleton feature support, not just binary presence.
