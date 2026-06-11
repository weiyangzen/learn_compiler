# Research: sources/bpf-next/arch/um/include/shared/kern.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/kern.h`
- Purpose: declares a handful of host libc/process helpers callable directly from UML kernel code.
- Important symbols: `printf`, `sbrk`, `pause`, `exit`.
- Dependencies/integration: used in early boot/runtime code where writing wrappers was avoided.
- Risks/study notes: this is an intentionally leaky kernel/user boundary unique to UML.
