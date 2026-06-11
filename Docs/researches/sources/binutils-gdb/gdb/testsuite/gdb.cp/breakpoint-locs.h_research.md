# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-locs.h

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-locs.h`
Header-only source of the shared inline target: `N1::C1::baz()` is `always_inline` and does a volatile increment-like operation on local `i`. This is the actual function body whose duplicated inline instances create multiple breakpoint locations in the two `.cc` files. Risk is compiler willingness to honor `always_inline`, though the attribute strongly nudges it.
