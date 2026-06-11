# Research: sources/bpf-next/arch/s390/include/asm/extmem.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/extmem.h`
Purpose/role: API for external memory/DCSS segment operations under s390. It defines segment type constants and functions to load, unload, save, query type, and switch sharing mode.

Dependencies/integration: this is hypervisor-facing memory-segment control, not generic RAM management. Study note: the comments encode an architectural limit (`MAX_DCSS_ADDR`) based on DEFSEG page-number constraints.
