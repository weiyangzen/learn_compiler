# Research: sources/bpf-next/arch/microblaze/lib/modsi3.S

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/lib/modsi3.S`
Assembly implementation of signed 32-bit modulo using the same style of bit-serial division support as `divsi3.S`. It is compiler-runtime glue; again, divide-by-zero returns `0`, which is a noteworthy semantic choice.
