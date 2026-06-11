# Research: sources/elfutils/libdwfl_stacktrace/libdwfl_stacktrace_next_prime.c

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libdwfl_stacktrace/libdwfl_stacktrace_next_prime.c`
Renames `next_prime` to `__libdwfl_stacktrace_next_prime` and reuses the generic implementation from `../lib/next_prime.c`. Its only purpose is symbol-local helper reuse for the stacktrace hash tables.
