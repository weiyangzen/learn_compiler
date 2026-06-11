# Research: sources/binutils-gdb/include/aout/stab_gnu.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/include/aout/stab_gnu.h`
GNU wrapper around `stab.def` that turns the macro table into `enum __stab_debug_code` and adds Solaris-specific `N_SO_*` language codes plus `NF_*` floating-point type tags. It depends on the include-time macro protocol used by `stab.def`; its role is typed access to STABS codes, and the main caveat is that the macro-include pattern is easy to misuse if included in the wrong context.
