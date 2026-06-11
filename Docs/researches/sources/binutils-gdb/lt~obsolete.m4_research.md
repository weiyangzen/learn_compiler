# Research: sources/binutils-gdb/lt~obsolete.m4

Source group: `group-000531-1783ae7ceaff`
Grouped report: `Docs/researches/groups/group-000531-1783ae7ceaff_research.md`

## `sources/binutils-gdb/lt~obsolete.m4`
- Purpose: aclocal compatibility shim. It reintroduces many old `AC_DEFUN` names as no-op placeholders so aclocal does not incorrectly pull in system libtool macros during bootstrap.
- Important symbols: `LTOBSOLETE_VERSION` and a long list of `m4_ifndef([NAME], [AC_DEFUN([NAME])])` stubs for withdrawn/relocated libtool macros.
- Dependencies/integration: intended for macro discovery rather than runtime logic; it complements the local libtool macro set so bootstrap tools prefer repository-local definitions.
- Risks/study notes: this file intentionally preserves historical names indefinitely for older aclocal compatibility; the risk is maintenance burden and stale compatibility surface, not runtime behavior.
