# Research: sources/bpf-next/include/linux/syscalls_api.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/syscalls_api.h`
- Purpose: compatibility/shim include that re-exports `syscalls.h`.
- Important symbols/config: none locally.
- Dependencies/integration: for code that wants a narrower include name without changing content.
- Risks/study notes: no independent semantics.
