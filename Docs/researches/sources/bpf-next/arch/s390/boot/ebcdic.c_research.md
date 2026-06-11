# Research: sources/bpf-next/arch/s390/boot/ebcdic.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/ebcdic.c`
- Purpose: boot build wrapper for the regular s390 EBCDIC conversion code.
- Important symbols: directly includes `../kernel/ebcdic.c`.
- Dependencies: real logic is elsewhere.
- Integration/risk/study notes: inclusion implies boot-time command-line/data handling needs the same EBCDIC helpers as the main kernel.
