# Research: sources/bpf-next/arch/mips/include/asm/mips-cpc.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-cpc.h`
Purpose: Cluster Power Controller register API layered on the CPS accessor framework. It defines CPC base discovery/probing helpers, register offsets and bitfields for power-up, sequencing, per-core commands/state, and other-core locking hooks; dependencies are `mips-cps.h`, `CPS_ACCESSOR_*`, and CM redirect infrastructure. Integration is cluster/core power sequencing and VP stop/start control; risk is that correct use depends on CM/CPC lock ordering and on hardware-specific sequencing delays not expressed in this header.
