# Research: sources/bpf-next/arch/s390/include/asm/isc.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/isc.h`
Defines assigned I/O interruption subclasses (`IO_SCH_ISC`, `PCI_ISC`, `AP_ISC`, etc.) and registration functions `isc_register()`/`isc_unregister()`. Its purpose is coordination: centralizing ISC usage so drivers do not collide on the limited 0..7 priority space. Integration is with channel, PCI, crypto, and alert interrupt sources.
