# Research: sources/bpf-next/include/asm-generic/current.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/current.h`
- Purpose: generic `current` task accessor.
- Key symbols: `get_current()` and `current` macro via `current_thread_info()->task`.
- Dependencies/integration: depends on `linux/thread_info.h`; foundational for task-local state access.
- Risks/study notes: only valid in C, not assembly; assumes `thread_info` embeds a `task` pointer.
