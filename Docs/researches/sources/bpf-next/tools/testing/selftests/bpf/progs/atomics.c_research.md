# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/atomics.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/atomics.c`
- Purpose: baseline non-arena atomic-operation coverage program for global and stack variables.
- Important symbols/config: feature-gated `skip_tests`, PID filter, and separate raw tracepoint programs for `add`, `sub`, `and`, `or`, `xor`, `cmpxchg`, and `xchg`; each records both mutated values and fetched return values in globals.
- Dependencies/integration: simpler sibling of `arena_atomics.c`, using standard globals rather than `__arena_global` storage and only GNU `__sync_*` builtins.
- Risks/study notes: good reference for expected semantics of each atomic builtin before adding arena/address-space complexity; all logic is dormant unless `ENABLE_ATOMICS_TESTS` is enabled.
