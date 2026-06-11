# Research: sources/bpf-next/arch/arm/include/asm/glue.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/glue.h`
Purpose: simple token-pasting helpers for the arch glue system. `__glue()`/`____glue()` are used widely by `glue-*` headers to synthesize backend symbol names. Integration role is purely preprocessor support. Risk/study: only active in kernel builds.
