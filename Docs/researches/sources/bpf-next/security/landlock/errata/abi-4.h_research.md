# Research: sources/bpf-next/security/landlock/errata/abi-4.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/errata/abi-4.h`
Purpose: documents and registers erratum 1 for ABI 4. Important symbols: `LANDLOCK_ERRATUM(1)`. Dependencies: included transitively by `errata.h`. Integration role: advertises the TCP socket identification fix so userspace can detect kernels that no longer overrestrict non-TCP stream protocols. Risks/study notes: wording shows errata numbering is independent from ABI numbering.
