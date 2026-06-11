# Research: sources/bpftrace/src/version.h.in

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/version.h.in`
CMake-configured header template defining build version and minimum supported kernel version constants. Integration role: compile-time version embedding and possibly startup compatibility checks. Risk is purely configuration drift if CMake substitutions are wrong.
