# Research: sources/bpf-next/drivers/edac/aspeed_edac.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/aspeed_edac.c`
- Purpose and integration: interrupt-driven Aspeed SDRAM EDAC driver for AST2400/2500/2600; probe requires ECC already enabled by firmware, creates a single-chip-select/single-channel `mem_ctl_info`, registers IRQs, and sets `edac_op_state = EDAC_OPSTATE_INT`.
- Important symbols and dependencies: MCR register set with write-protect password; `regmap_reg_write()` temporarily unlocks the controller register window, so the driver wraps raw MMIO behind a custom `regmap`; `mcr_isr()` reads error counters and saved addresses, clears status with `ASPEED_MCR_INTR_CTRL_CLEAR`, then delegates to `count_rec()` and `count_un_rec()`; `init_csrows()` derives physical memory range from the DT `/memory` node and DDR3/DDR4 mode from `ASPEED_MCR_CONF`.
- Risks and study notes: `aspeed_regmap` is a file-global singleton, so the code assumes one active instance; recoverable reporting only has the last recoverable address and unrecoverable reporting only has the first unrecoverable address, with no syndrome support; probe hard-fails if U-Boot did not configure ECC, so this driver is tightly coupled to boot firmware policy.
