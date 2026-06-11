# Research: sources/bpf-next/security/landlock/errata/abi-1.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/errata/abi-1.h`
Purpose: documents and registers erratum 3 for ABI 1. Important symbols: `LANDLOCK_ERRATUM(3)`. Dependencies: included by `errata.h` when ABI 1 support is considered. Integration role: marks the disconnected-directory rename/link fix as user-visible for old ABI consumers. Risks/study notes: this is documentation-plus-registration only; actual enforcement changes are elsewhere.
