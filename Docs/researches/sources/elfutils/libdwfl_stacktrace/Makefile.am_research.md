# Research: sources/elfutils/libdwfl_stacktrace/Makefile.am

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libdwfl_stacktrace/Makefile.am`
Build script for the experimental `libdwfl_stacktrace` static and PIC archives, exporting `libdwfl_stacktrace.h` and listing tracker/sample sources plus helper `libdwfl_stacktrace_next_prime.c`. It pulls headers from `libelf`, `libebl`, `libdw`, `libdwelf`, and `libdwfl`, emits a manifest file from object names, and is clearly integrated as an internal library (`noinst_LIBRARIES`), not an installed shared object.
