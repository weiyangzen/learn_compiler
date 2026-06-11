# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/exceptions_fail.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/exceptions_fail.c`
Purpose: negative exception suite proving `bpf_throw()` is rejected under locks, RCU/preempt/IRQ-disabled regions, callbacks, leaked refs, invalid exception callback signatures, direct callback invocation, and similar illegal contexts. Important symbols are private lock/tree globals, many helper globals/subprogs, timer callback, and a large set of `__failure` programs with exact `__msg`; integration is verifier-message testing, with deliberate dependence on exact safety rules and diagnostics.
