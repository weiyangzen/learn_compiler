# Research: sources/bpf-next/arch/mips/include/asm/sn/sn0/arch.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/arch.h`
- Purpose: basic SN0 architectural sizing constants.
- Important symbols: `MAXCPUS`, `MAX_NASIDS`, region limits, `MAX_MEM_SLOTS`, `SLOT_SHIFT`, `CPUS_PER_NODE`.
- Integration: used throughout SN0 topology and memory-discovery code to size tables and reason about hardware limits.
- Risks/study notes: several limits change with `CONFIG_SGI_SN_N_MODE`, so consumers must not treat them as universal across all SN0 builds.
