# Research: sources/bpf-next/arch/sparc/lib/U3memcpy.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/U3memcpy.S`
UltraSPARC-III memcpy template, with large-copy VIS-half paths, prefetching, 64-byte block stores, and smaller aligned/unaligned integer tails. Important symbols include many `U3_retl_*` exception-return helpers, the three main thresholds (`len==0`, `<16`, `<192`), and the large-copy path that aligns destination to 64 bytes, then streams 64-byte blocks via faligndata into `STORE_BLK`. Dependencies are `visasm.h`, `asi.h`, wrapper overrides, and FP-state handling; integration is behind `U3copy_*` and `U3patch.S`. Risks: complex VIS/exception interplay, careful no-read-past-end logic, and wrapper asymmetry on `PREAMBLE`.
