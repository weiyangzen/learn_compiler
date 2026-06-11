# Research: sources/bpf-next/tools/include/uapi/asm-generic/errno-base.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/asm-generic/errno-base.h`
- Purpose: base Linux errno number definitions `1..34`.
- Important symbols: `EPERM` through `ERANGE`.
- Dependencies: none.
- Integration role: foundational include for wider errno sets.
- Risks/study notes: pure constant header; ABI-sensitive because userspace/kernel error-number agreement must not drift.
