# Research: sources/bpf-next/arch/arm/lib/memmove.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/memmove.S`
Implements overlap-safe `memmove`; non-overlapping ranges tail-call into `__memcpy`, otherwise a backward-copy engine mirrors the forward `copy_template.S` logic. Important points are the overlap test `subs ip, r0, r1; cmphi r2, ip`, backward aligned/misaligned bulk loops, and unwind annotations. Risk is the usual complexity of reverse misaligned copy reconstruction.
