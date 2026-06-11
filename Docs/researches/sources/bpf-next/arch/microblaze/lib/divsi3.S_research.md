# Research: sources/bpf-next/arch/microblaze/lib/divsi3.S

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/lib/divsi3.S`
Assembly implementation of signed 32-bit division with register save/restore and a bit-serial algorithm. It is exported as compiler support; the notable semantic risk is that divide-by-zero returns `0` instead of trapping.
