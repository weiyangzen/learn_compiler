# Research: sources/bpf-next/arch/microblaze/include/asm/cpuinfo.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/cpuinfo.h`
Purpose: structures and helpers describing MicroBlaze CPU/PVR/cache/family capabilities. Key pieces are `struct cpuinfo`, lookup-table declarations, global `cpuinfo`, setup entry points, and helper `fcpu()` for DT property reads. Integration role is arch capability discovery from DT/PVR.
