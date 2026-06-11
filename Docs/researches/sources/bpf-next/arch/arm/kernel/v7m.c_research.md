# Research: sources/bpf-next/arch/arm/kernel/v7m.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/v7m.c`
Implements `armv7m_restart()` for Cortex-M style ARMv7-M by writing `SYSRESETREQ` with the AIRCR key after `dsb()` barriers. Dependencies are just MMIO, ARM barriers, and `asm/v7m.h`; its role is a minimal platform-independent restart primitive for the v7-M port.
