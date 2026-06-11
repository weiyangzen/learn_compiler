# Research: sources/bpf-next/arch/microblaze/lib/cmpdi2.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/lib/cmpdi2.c`
Compiler-runtime signed 64-bit compare returning libgcc’s `0/1/2` convention. It is small but ABI-relevant because generated code may depend on exactly those return encodings.
