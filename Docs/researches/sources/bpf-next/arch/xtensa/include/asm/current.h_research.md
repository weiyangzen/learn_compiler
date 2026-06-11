# Research: sources/bpf-next/arch/xtensa/include/asm/current.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/current.h`
Purpose: current-task accessor for C and asm.
Key pieces: `get_current()` from `current_thread_info()->task`; asm `GET_CURRENT` macro via `GET_THREAD_INFO`.
Integration/risk/study: simple but performance-critical; relies on thread-info layout contracts.
