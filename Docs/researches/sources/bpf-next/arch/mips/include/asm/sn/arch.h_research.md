# Research: sources/bpf-next/arch/mips/include/asm/sn/arch.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/arch.h`
- Purpose: SGI SN architectural identity/types glue.
- Important symbols: `cputonasid(cpu)`, `cputoslice(cpu)`, and invalid sentinel values for NASID/PNODE/module/partition.
- Integration: provides generic macros over platform-populated `sn_cpu_info`, used by higher-level SN code without directly depending on implementation details.
- Risks/study notes: `sn_cpu_info` is assumed external and correctly initialized elsewhere; this header is a thin adapter, not a standalone implementation.
