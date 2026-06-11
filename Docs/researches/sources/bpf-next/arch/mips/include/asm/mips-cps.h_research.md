# Research: sources/bpf-next/arch/mips/include/asm/mips-cps.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-cps.h`
Purpose: common CPS framework glue for CM/CPC/GIC. It provides the generic accessor-generation macros for 32/64-bit MMIO, includes the CM/CPC/GIC APIs, and exposes topology helpers such as `mips_cps_numclusters()`, `mips_cps_numcores()`, `mips_cps_numiocu()`, `mips_cps_numvps()`, and `mips_cps_multicluster_cpus()`; dependencies are CPU topology data, `mips_cm_is64`, raw IO, and Linux bitfield/cpumask support. Integration is the core abstraction layer for coherent multi-cluster MIPS systems; study note: the 64-bit accessor fallbacks and redirect-based cross-cluster reads are the key mechanisms to understand.
