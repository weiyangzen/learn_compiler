# Research: sources/bpf-next/include/linux/hidden.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hidden.h`
- Purpose: apply GCC hidden symbol visibility for position-independent kernel code to avoid GOT-based external symbol accesses.
- Important symbols: single `#pragma GCC visibility push(hidden)`.
- Dependencies/integration: compiler-specific header used as part of a visibility push/pop include pattern elsewhere.
- Risks: by itself this changes compilation state, so ordering and matching pop are essential; misuse can silently alter linkage semantics.
- Study notes: this is build/toolchain plumbing, not runtime logic.
