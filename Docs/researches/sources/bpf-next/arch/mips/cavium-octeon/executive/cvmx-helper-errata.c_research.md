# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-errata.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-errata.c`
- Purpose: implements a specific Octeon erratum workaround for QLM second-order CDR.
- Important symbols: `__cvmx_helper_errata_qlm_disable_2nd_order_cdr()` initializes QLM JTAG, shifts a 1072-bit pattern across four lanes, and updates the chain.
- Dependencies/integration: depends on JTAG helper routines; invoked from generic helper initialization for CN52XX pass 1.
- Risks/study notes: explicitly warns that these routines are chip-damaging if misused; bitfield positions in comments are the core audit artifact.
