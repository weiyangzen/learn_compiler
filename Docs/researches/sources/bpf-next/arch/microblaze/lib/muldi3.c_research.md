# Research: sources/bpf-next/arch/microblaze/lib/muldi3.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/lib/muldi3.c`
Compiler-runtime 64-bit multiply built from half-word partial products via `DWunion`. It depends on `libgcc.h` layout and exists for configurations without native 64-bit multiply support; correctness hinges on the multiword arithmetic macros rather than hardware features.
