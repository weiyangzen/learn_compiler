# Research: sources/bpf-next/drivers/edac/ti_edac.c

Source group: `group-001283-0c6df3c9a6c0`
Grouped report: `Docs/researches/groups/group-001283-0c6df3c9a6c0_research.md`

## `sources/bpf-next/drivers/edac/ti_edac.c`
- Purpose: TI EMIF DDR2/DDR3 ECC platform driver for DRA7 and Keystone/K2 families. It configures a single EDAC memory controller, derives DIMM geometry from EMIF registers, and reports ECC interrupts.
- Important symbols/config: `ti_edac_setup_dimm()` interprets `EMIF_SDRAM_CONFIG` differently for DRA7 vs K2; `ti_edac_isr()` reports 1-bit, 2-bit, and write ECC faults; OF match data selects `EMIF_TYPE_DRA7` vs `EMIF_TYPE_K2`.
- Dependencies/integration: uses OF/platform resources, MMIO EMIF registers, IRQs, and EDAC core. `_emif_get_id()` enumerates matching DT nodes to assign deterministic controller IDs based on translated base addresses.
- Risks: DIMM size/type inference is tightly bound to SoC-specific SDRAM configuration bit layouts; `memsize = 1 << bits` assumes `bits` stays in safe range and encodes total bytes directly. Error reporting carries very limited location detail beyond logged address.
- Study notes: compact driver, good for understanding a straightforward platform EDAC pattern: map regs, allocate `mci`, derive geometry, request IRQ, enable ECC thresholds/interrupts.
