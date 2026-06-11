# Research: sources/bpf-next/arch/s390/boot/head_kdump.S

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/head_kdump.S`
- Purpose: kdump-specific early boot/relocation logic for s390.
- Important symbols/config: with `CONFIG_CRASH_DUMP`, `startup_kdump` checks whether the relocated kernel is already in place, copies a small data mover to low memory and reserved memory, swaps the new image into place page-by-page, then restarts into `startup`; without crash-dump support it enters disabled wait forever.
- Dependencies: uses `sigp` architecture switching, position-independent assembly, and shared `startup` entry from `head.S`.
- Integration/risk/study notes: relocation is intentionally self-contained and PIC; page-copy choreography is the main study area because it must safely replace the old image while executing.
