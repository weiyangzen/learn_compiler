# Research: sources/bpf-next/arch/arm/include/asm/tcm.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/tcm.h`
Purpose: TCM (ITCM/DTCM) section annotations and allocator/setup hooks. Key symbols/config: `__tcmdata`, `__tcmconst`, `__tcmfunc`, `__tcmlocalfunc`, `tcm_alloc/free`, presence probes, and `tcm_init()`. Dependencies/integration: linker script places `.tcm.*`; runtime code can allocate/use tightly coupled memory if `CONFIG_HAVE_TCM`. Risks/study notes: long-call annotation on `__tcmfunc` matters because callers may be outside TCM address range.
