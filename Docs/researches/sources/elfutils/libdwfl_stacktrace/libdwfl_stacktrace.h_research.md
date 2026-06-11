# Research: sources/elfutils/libdwfl_stacktrace/libdwfl_stacktrace.h

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libdwfl_stacktrace/libdwfl_stacktrace.h`
Public, explicitly experimental API for multi-process tracking and sample-based unwinding: tracker creation, cached ELF access, PID lookup, Linux proc `find_elf` adapter, generic sample unwinding, perf sample unwinding, and preferred perf register masks. It depends directly on `libdwfl.h` types and documents ownership/lifetime expectations; study notes are that the API is not stable, relies on callers keeping `Elf *` valid across `Dwfl` lifetime, and exposes perf-specific concepts through libebl-backed abstractions.
