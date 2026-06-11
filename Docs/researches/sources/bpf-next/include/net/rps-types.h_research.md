# Research: sources/bpf-next/include/net/rps-types.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/rps-types.h`
- Purpose: tagged-pointer helpers for RPS table storage.
- Important symbols: `typedef unsigned long rps_tag_ptr`, `rps_tag_to_log`, `rps_tag_to_mask`, `rps_tag_to_table`.
- Dependencies: none besides integer types.
- Integration role: encodes table pointer plus low-bit metadata (`ilog2(size)`) in a single word for fast RPS lookups.
- Risks/study notes: assumes at least 5 low pointer bits are available/aligned; this is a low-level representation contract used by `rps.h`.
