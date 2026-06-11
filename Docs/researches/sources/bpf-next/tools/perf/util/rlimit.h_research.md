# Research: sources/bpf-next/tools/perf/util/rlimit.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/rlimit.h`
- Purpose: declarations for rlimit helpers and escalation state enum.
- Important symbols: `enum rlimit_action`, `rlimit__bump_memlock()`, `rlimit__increase_nofile()`.
- Dependencies/config: none beyond standard types.
- Integration role: lets callers coordinate repeated NOFILE escalation attempts.
- Risks: header does not include `stdbool.h`, so it relies on transitive inclusion elsewhere.
- Study notes: API is deliberately tiny and stateful only through caller-owned enum value.
