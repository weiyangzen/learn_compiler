# Research: sources/bpf-next/include/net/psp.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/psp.h`
- Purpose: umbrella include for the PSP subsystem.
- Important symbols: only includes `uapi/linux/psp.h`, `net/psp/functions.h`, and `net/psp/types.h`.
- Dependencies: delegated to subheaders.
- Integration role: convenience top-level include for PSP consumers.
- Risks/study notes: explicit comment says no code should live here, so real semantics are entirely in the included headers.
