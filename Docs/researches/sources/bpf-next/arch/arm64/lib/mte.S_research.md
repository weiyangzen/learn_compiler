# Research: sources/bpf-next/arch/arm64/lib/mte.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/mte.S`
ARMv8.5-MTE assembly helpers for tag maintenance: clear/copy/save/restore page tags, combined zero+tag clear, and ptrace-style tag transfer to/from user buffers. Key architectural dependencies are `LDGM/STGM`, `STZG/STZ2G`, `GMID_EL1`, and MTE granule/page constants. Integration role is core support for page allocation, migration, ptrace, and swap-like tag preservation; risk is strong dependence on exact MTE block-size semantics and user-fault fixups.
