# Research: sources/bpf-next/drivers/edac/dmc520_edac.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/dmc520_edac.c`
- Purpose and integration: interrupt-driven EDAC driver for Arm DMC-520; it can discover up to 10 named interrupt lines but currently only DRAM CE/UE paths are decoded into EDAC reports.
- Important symbols and dependencies: `dmc520_irq_configs[]` maps DT IRQ names to bit masks; helpers introspect ECC enablement, scrub mode, memory type, device width, rank count, and rank size from controller registers; `dmc520_handle_dram_ecc_errors()` gathers latched rank/bank/row/col and count, then reports through `edac_mc_handle_error()` under `error_lock`; probe allocates one chip-select layer per rank, requests all present IRQs, clears/enables only discovered masks, and registers with EDAC in interrupt mode.
- Risks and study notes: `dmc520_edac_remove()` initializes `irq_mask_all` to zero and clears interrupts before it is populated, so the disable write does not actually mask discovered interrupts; PFN/offset are not reconstructed, so reports are rank-scoped with textual bank/row/col detail only; code explicitly ignores non-DRAM interrupt causes even though it requests them.
