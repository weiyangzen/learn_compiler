# Research: sources/bpf-next/arch/mips/include/asm/mach-au1x00/prom.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/prom.h`
PROM/environment interface declarations for Au1x00 boot code. It exposes `prom_argc`, `prom_argv`, `prom_envp`, plus helpers for command-line initialization, env lookup, and extracting an Ethernet address. Integration role is early boot firmware handoff. Study note: all behavior is external; this header just fixes the visible interface.
