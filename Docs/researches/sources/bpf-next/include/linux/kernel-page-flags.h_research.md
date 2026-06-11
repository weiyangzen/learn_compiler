# Research: sources/bpf-next/include/linux/kernel-page-flags.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kernel-page-flags.h`
- Purpose: extends the UAPI page-flags list with extra kernel-internal/debugging flag numbers.
- Important symbols: `KPF_RESERVED`, `KPF_MLOCKED`, `KPF_OWNER_2`, `KPF_PRIVATE`, `KPF_ARCH*`, `KPF_SOFTDIRTY`.
- Dependencies: `<uapi/linux/kernel-page-flags.h>`.
- Integration role: used by kernel page-inspection/debugging interfaces that need names/indices beyond the strict userspace ABI set.
- Risks: comment explicitly says these are “subject to change”; consumers must not treat them as stable ABI.
- Study notes: this is numbering only, not state definitions.
