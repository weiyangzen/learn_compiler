# Research: sources/bpf-next/arch/loongarch/lib/memmove.S

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/memmove.S`
- Purpose: overlap-safe memory move built on forward `__memcpy` and reverse-copy helpers.
- Important symbols: `memmove` dispatches to `__memcpy` if `dst < src`, to `__rmemcpy` if overlap requires backward copy, or returns immediately if equal.
- Dependencies/integration: reverse fast path mirrors `memcpy` but walks backward from the end.
- Risks/study notes: correctness depends on the initial address ordering check; reverse path still uses the shared `__memcpy_small` for small sizes, which is safe because the branch only goes there when direction logic has already chosen backward handling.
