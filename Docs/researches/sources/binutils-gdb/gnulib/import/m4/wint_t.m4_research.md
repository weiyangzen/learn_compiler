# Research: sources/binutils-gdb/gnulib/import/m4/wint_t.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/wint_t.m4`
Detects `wint_t` and whether gnulib headers must override it. `gt_TYPE_WINT_T` checks presence, then verifies that `sizeof (wint_t) >= sizeof (int)` to decide `GNULIBHEADERS_OVERRIDE_WINT_T`; `gl_TYPE_WINT_T_PREREQ` separately checks for `<crtdefs.h>`. This is ABI-sensitive because it influences both `<wchar.h>` and `<wctype.h>` type exposure.
