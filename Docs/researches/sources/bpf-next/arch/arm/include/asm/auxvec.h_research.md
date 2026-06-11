# Research: sources/bpf-next/arch/arm/include/asm/auxvec.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/auxvec.h`
Purpose: thin wrapper exposing ARM auxvec definitions to kernel code. It only includes `<uapi/asm/auxvec.h>`, so integration is purely ABI surfacing for ELF auxiliary vector constants. Risk/study: no local logic here; the real content is in the UAPI header.
