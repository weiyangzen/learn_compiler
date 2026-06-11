# Research: sources/bpftrace/src/arch/ppc64.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/arch/ppc64.cpp`
Purpose: PPC64 specialization with endian-aware ABI details. Important symbols: `__TARGET_ARCH_powerpc`, `gpr[]`/special register mappings, `argument_stack_offset()` differing for little vs big endian, and watchpoint modes `r/w/rw`. Dependencies/integration: feeds PowerPC probe register access and calling convention logic. Risks/study notes: endianness is compile-time, so produced behavior is host-build dependent; no raw `regs[N]` aliases are exposed unlike several other arch files.
