# Research: sources/bpf-next/tools/thermal/tmon/Makefile

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/tmon/Makefile`
- Purpose: builds the ncurses-based `tmon` thermal monitor.
- Important symbols/config: pulls `Build.include` for `cc-option`, sets `VERSION=1.0`, links math/pthread and ncurses/panel via pkg-config fallback logic, object list `tmon.o tui.o sysfs.o pid.o`.
- Dependencies: ncurses/panel development packages and additional source files not shown (`tmon.c`, `tui.c`, `tmon.h`).
- Integration role: older interactive thermal tool build recipe.
- Risks: dynamic pkg-config probing can vary across environments; some objects referenced are outside this prompt, so only partial behavior is visible here.
- Study notes: includes a `valgrind` convenience target and simple install/uninstall targets.
