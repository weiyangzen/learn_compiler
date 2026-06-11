# Research: sources/binutils-gdb/include/aout/hp.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/include/aout/hp.h`
HP-UX-specific override of `struct exec` and associated macros for a.out handling, then inclusion of `../a.out.gnu.h` with adjusted `N_MAGIC/N_MACHTYPE/N_BADMAG` behavior and HP machine IDs. It is explicitly marked obsolete, so its integration role is legacy compatibility; the main risk is tight macro coupling and historical assumptions about HP layouts.
