# Research: sources/binutils-gdb/sim/igen/local.mk

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/igen/local.mk`
- Purpose: build rules for the `igen` generator and its helper tools.
- Key configuration: builds `%D%/libigen.a` from generator sources including `lf.c`, `misc.c`, `table.c`; builds `igen` as a build-host tool via `*_FOR_BUILD` variables; disables ASan leak detection during `igen` execution with `ASAN_OPTIONS=detect_leaks=0`.
- Dependencies/integration: `igen` is treated as build-time-only, not target runtime code; extra standalone developer tools (`filter`, `gen`, `ld-cache`, `ld-decode`, `ld-insn`, `table`) are linked from the same library.
- Risks/study notes: the explicit ASan leak suppression confirms known leakiness in `igen`; custom archive/link rules mean this subtree intentionally bypasses some default Automake target-tool assumptions.
