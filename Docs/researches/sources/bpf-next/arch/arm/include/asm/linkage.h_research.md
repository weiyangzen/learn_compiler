# Research: sources/bpf-next/arch/arm/include/asm/linkage.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/linkage.h`
Purpose: ARM assembly linkage helpers. It defines alignment strings and `ENDPROC(name)` as an ARM-specific function terminator macro building on generic `END(name)`. Integration role is assembly symbol hygiene. Risk/study: minimal and assembler-only in practice.
