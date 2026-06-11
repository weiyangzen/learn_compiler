# Research: sources/bpf-next/arch/s390/include/asm/diag.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/diag.h`
Purpose/role: the main s390 diagnose-call interface, with diagnose statistics, inline wrappers, a large set of packed architected data structures, and AMODE31 fallback operation declarations. It covers DIAG subfunctions such as `0x0c`, `0x10`, `0x14`, `0x204`, `0x210`, `0x224`, `0x26c`, `0x318`, `0x49c`, and more.

Dependencies/integration: ties hypervisor/VM services, channel I/O, SCLP capability state, and low-level exception handling together. Risks/study notes: almost every layout is hardware ABI and tightly packed, `diag10_range()` uses exception-table fixups for unavailable instructions, and the AMODE31 ops table exists specifically because some diagnose handlers must run in 31-bit text.
