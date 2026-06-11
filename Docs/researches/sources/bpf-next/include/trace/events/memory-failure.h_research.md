# Research: sources/bpf-next/include/trace/events/memory-failure.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/memory-failure.h`
- Purpose: traces hardware-memory-failure recovery outcomes for poisoned pages.
- Important symbols: enum/string tables `MF_ACTION_RESULT` and `MF_PAGE_TYPE`, exported and used by `memory_failure_event(pfn, type, result)`.
- Dependencies/integration: include guard plus `TRACE_INCLUDE_FILE memory-failure` support the hyphenated filename. Risk/study note: page-type/result numbers are meaningful because of the symbolic mapping here; without it they would be opaque MM failure codes.
