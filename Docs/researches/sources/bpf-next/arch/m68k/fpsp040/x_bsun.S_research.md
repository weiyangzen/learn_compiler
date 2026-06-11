# Research: sources/bpf-next/arch/m68k/fpsp040/x_bsun.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/x_bsun.S`
`fpsp_bsun` is a small branch/set-on-unordered exception wrapper that snapshots minimal state, copies `EXC_PC` into `USER_FPIAR` for 68881/68882 compatibility, restores state, and tail-branches to `real_bsun`. Its only substantial dependency is `real_bsun`; integration-wise it is a compatibility shim, and the main risk is frame-layout sensitivity around `EXC_PC` and `USER_FPIAR`.
