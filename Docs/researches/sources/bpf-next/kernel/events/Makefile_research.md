# Research: sources/bpf-next/kernel/events/Makefile

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/events/Makefile`
- Purpose: defines perf/events object composition.
- Important symbols/config: always builds `core.o`, `ring_buffer.o`, `callchain.o`; conditionally adds `hw_breakpoint.o`, `hw_breakpoint_test.o`, `uprobes.o`.
- Dependencies/integration: `CONFIG_HAVE_HW_BREAKPOINT`, `CONFIG_HW_BREAKPOINT_KUNIT_TEST`, and `CONFIG_UPROBES` decide optional perf subsystems and tests.
- Risks/study notes: this file expresses feature surface more than behavior; `callchain.o` is unconditional, so stack-trace support is a base dependency of the events subsystem here.
