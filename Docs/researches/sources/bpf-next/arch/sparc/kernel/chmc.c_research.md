# Research: sources/bpf-next/arch/sparc/kernel/chmc.c

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/chmc.c`
Purpose: UltraSPARC-III memory-controller driver and DIMM-location decoder for ECC reporting, supporting both Safari and JBUS controllers. Important symbols: `chmc`/`jbusmc` state, `mc_list_*()`, syndrome-to-pin/DIMM mapping helpers, register decode logic, `*_print_dimm()`, controller probes, and `register_dimm_printer()`. Integration/risk/study: the key integration role is translating physical-address/syndrome data into board DIMM labels using OF `memory-layout`; risks include heavy dependence on undocumented property formats, CPU-specific ASI access paths, and a visible locking inconsistency where `chmc_destroy()` uses plain `list_del()` instead of the locked helper.
