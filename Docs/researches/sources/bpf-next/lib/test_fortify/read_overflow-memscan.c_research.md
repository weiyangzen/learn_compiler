# Research: sources/bpf-next/lib/test_fortify/read_overflow-memscan.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/read_overflow-memscan.c`
- Purpose: fortify read-overflow testcase for `memscan`.
- Important symbols: `TEST` is `memscan(small, 0x7A, sizeof(small) + 1)`.
- Dependencies/config: `test_fortify.h`.
- Integration role: covers another scanning API routed through fortify checks.
- Risks/study notes: behavior is only meaningful through compiler instrumentation, not at runtime.
