# Research: sources/bpf-next/include/vdso/time.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/time.h`
Purpose: defines `struct timens_offset`, the per-clock namespace offset used by time-namespace VVAR pages. It is small but central to timens-aware fast/slow path calculations.
