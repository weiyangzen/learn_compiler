# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_emmc_pll_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/psoc_emmc_pll_regs.h`
- Auto-generated register offsets for the `PSOC_EMMC_PLL` instance, one of several PLL blocks with the same template.
- Important symbols: base PLL parameters (`NR`, `NF`, `OD`, `NB`, `CFG`), lock/loss handling (`LOSE_MASK`, `LOCK_INTR`, `LOCK_BYPASS`, `RST`, `DATA_CHNG`), divider programming (`DIV_FACTOR_*`, `DIV_FACTOR_CMD_*`, `DIV_SEL_*`, `DIV_EN_*`, `DIV_FACTOR_BUSY_*`), clock gating/relaxation, and reference/frequency monitor registers.
- Integration role: provides the address map needed to program or monitor the eMMC-domain clock tree. Risk is mostly operational: these are low-level clock-control registers with no field masks here, so any caller needs an external spec or sibling mask header elsewhere. Study notes: compare this file with the MME and PCI PLL headers; they are structurally identical except for base address.
