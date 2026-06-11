# Research: sources/bpf-next/drivers/edac/cpc925_edac.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/cpc925_edac.c`
- Purpose and integration: EDAC support for the IBM CPC925 bridge/memory controller plus two auxiliary `edac_device` instances for CPU interface faults and HyperTransport link faults; the module is poll-only and adds synthetic platform devices for the non-memory error sources.
- Important symbols and dependencies: custom reversed-bit numbering via `CPC925_BIT()`, extensive register definitions for API/MC/HT blocks, `cpc925_init_csrows()` for DIMM sizing from `MBMR/MBBAR`, `cpc925_mc_get_pfn()` for reconstructing PFN/offset from `MEAR`, and separate `check()` routines for DRAM, CPU interface, and HT link. Depends on OF memory/CPU nodes, platform MMIO, EDAC MC core, and EDAC device core.
- Risks and study notes: comments explicitly say disabling some detection bits on unload can cause machine checks on later re-enable, so exit intentionally leaves hardware state armed; the auxiliary `edac_device`s share the MC MMIO window and must be deleted before the MC device; `cpc925_mc_check()` sets `syndrome = mesr | (MESR_ECC_SYN_H_MASK | MESR_ECC_SYN_L_MASK)`, which visibly forces the syndrome mask bits on and makes the downstream channel decode look suspect.
