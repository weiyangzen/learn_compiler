# Research: sources/bpf-next/arch/s390/include/asm/page-states.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/page-states.h`
Wraps the ESSA instruction for page state management (CMMA/page volatility tracking). It defines command numbers, global `cmma_flag`, raw `essa()` inline asm, and helpers to set unused/stable states, with `__arch_set_page_nodat()`/`__arch_set_page_dat()` acting only when CMMA is active. Integration is with memory state management and possibly virtualization migration; risk is that behavior changes materially with `cmma_flag` values 0/1/2.
