# Research: sources/binutils-gdb/config/ld-symbolic.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/ld-symbolic.m4`
Purpose: probe GNU ld support for `-Bsymbolic-functions` and `--dynamic-list-cpp-new`.

Important symbols/configuration: `ACX_PROG_LD_GNU_SYMBOLIC`, `ACX_PROG_LD_GNU_DYNAMIC_LIST_CPP_NEW`; set `SYMBOLIC_LDFLAGS` and `DYNAMIC_LIST_CPP_NEW_LDFLAGS`. Dependencies: `LD --help`, GNU ld detection via `AC_LIB_PROG_LD_GNU`. Integration role: provides linker hardening/ABI-control flags for shared-library builds. Risks/study notes: second flag is only considered if symbolic-functions is supported too.
