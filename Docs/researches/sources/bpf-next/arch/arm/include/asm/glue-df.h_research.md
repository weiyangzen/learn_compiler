# Research: sources/bpf-next/arch/arm/include/asm/glue-df.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/glue-df.h`
Purpose: compile-time selection of the data-abort handler model. It chooses `CPU_DABORT_HANDLER` from Kconfig variants such as `v4_early_abort`, `v6_early_abort`, or `v7_early_abort`, with `MULTI_DABORT` marking mixed builds. Integration role is exception-entry glue for data abort handling. Risks/study: wrong config selection would bind the wrong low-level abort semantics.
