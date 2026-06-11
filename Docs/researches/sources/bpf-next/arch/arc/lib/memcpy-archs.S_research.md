# Research: sources/bpf-next/arch/arc/lib/memcpy-archs.S

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/lib/memcpy-archs.S`
This is the general ARCv2 `memcpy` that handles aligned destinations and arbitrarily aligned sources without relying on unaligned accesses. It aligns the destination, then has separate source-offset cases (0, 1, 2, 3 bytes) using shifts/merges with endian-specific macros and wide-copy loops. Integration role is the safe optimized memcpy for ARCv2 when unaligned accesses are not assumed. Risks: the case-split logic is intricate, and endian-specific merge/extract macros are easy places for latent corruption bugs.
