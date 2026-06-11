# Research: sources/bpf-next/include/linux/auxvec.h

Source group: `group-003743-280c4fcde8de`
Grouped report: `Docs/researches/groups/group-003743-280c4fcde8de_research.md`

## `sources/bpf-next/include/linux/auxvec.h`
- Purpose: kernel-side include wrapper for auxiliary vector constants plus one local size macro.
- Important symbols/config: includes `<uapi/linux/auxvec.h>` and defines `AT_VECTOR_SIZE_BASE 24`, documented as the count of base auxv entries excluding `AT_NULL`, `AT_IGNORE`, and `AT_NOTELF`.
- Dependencies: actual `AT_*` constants come from the UAPI header.
- Integration role: gives kernel code a canonical base auxv size constant alongside the UAPI definitions.
- Risks/study notes: `AT_VECTOR_SIZE_BASE` is tightly coupled to the set of defined `AT_*` entries “above”; if the UAPI list changes, this count must be updated consistently.
