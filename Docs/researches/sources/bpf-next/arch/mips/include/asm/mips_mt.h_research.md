# Research: sources/bpf-next/arch/mips/include/asm/mips_mt.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips_mt.h`
Purpose: small common declaration header for MIPS MT support. It exposes `tclimit`, `vpelimit`, the MT FPU cpumask/threshold globals, optional `mips_mt_set_cpuoptions()`, and `mt_class`; dependencies are `cpumask.h` and `struct class`. Integration is policy/configuration sharing across MT-capable kernel models; it is intentionally declarative, so study must continue in the implementation files.
