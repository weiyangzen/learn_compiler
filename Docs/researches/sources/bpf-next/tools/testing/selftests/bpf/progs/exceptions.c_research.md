# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/exceptions.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/exceptions.c`
Purpose: broad experimental exception/throw/assert behavior suite covering unwind through globals/statics, tail calls, extension hooks, callbacks, subprogs, asserts, and stack-argument paths. Important symbols include `jmp_table`, many `bpf_throw()` sites, exception callbacks via `__exception_cb`, assert helper globals, `check_assert` macro expansion, and architecture-gated stack-arg tests; integration depends on `bpf_experimental.h`, and risks are feature-gated behavior plus heavy reliance on exception semantics rather than conventional packet logic.
