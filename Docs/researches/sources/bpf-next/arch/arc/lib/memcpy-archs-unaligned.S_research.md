# Research: sources/bpf-next/arch/arc/lib/memcpy-archs-unaligned.S

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/lib/memcpy-archs-unaligned.S`
This ARCv2 `memcpy` variant assumes unaligned memory accesses are efficient/allowed and therefore implements a much simpler bulk-copy loop using `ldd/std` or `ld/st` plus byte tail copy. `CONFIG_ARC_HAS_LL64` changes the transfer width and loop chunk size. Integration role is the fast memcpy path when `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS` is enabled. Risk: correctness/performance depends on the CPU truly tolerating unaligned accesses as configured.
