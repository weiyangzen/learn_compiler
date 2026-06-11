# Research: sources/bpf-next/arch/s390/boot/kmsan.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/kmsan.c`
- Purpose: stub implementation satisfying KMSAN boot linkage.
- Important symbols: `kmsan_unpoison_memory()` is intentionally empty.
- Dependencies/integration: avoids bringing full KMSAN runtime into decompressor/early boot.
- Risks/study notes: early boot does not actually track/unpoison shadow state here; memory-sanitizer expectations are deferred until later initialization.
