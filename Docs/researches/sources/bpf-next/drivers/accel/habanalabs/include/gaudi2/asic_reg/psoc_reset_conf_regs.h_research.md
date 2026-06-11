# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_reset_conf_regs.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_reset_conf_regs.h`
Purpose: auto-generated MMIO address map for the `PSOC_RESET_CONF` register block.

Important symbols/configuration: `mmPSOC_RESET_CONF_*` macros enumerate the full block. The layout is highly regular: grouped reset-cause registers, then global indicators like `SOFT_RST`, `SW_ALL_RST`, `UNIT_RST_N`, then per-unit reset registers, then a long `*_CLK_RST_CTRL` array. Address spacing is mostly 4-byte increments, which suggests 32-bit registers.

Dependencies: field-level interpretation comes from `psoc_reset_conf_masks.h`. Counts of repeated registers line up with visible hardware replication elsewhere (`TPC_0..24`, `NIC_0..11`, `PLL_L_0..31`, etc.).

Integration role: this is the concrete address layer used by the Gaudi2 driver to program PSOC-mediated resets, global resets, per-unit resets, and per-instance clock/reset controls.

Risks: the address set is very large and index-heavy; off-by-one bugs are plausible if code derives register names from topology incorrectly. Since the file is generated, any hand-maintained code that duplicates offsets is a liability.

Study notes: useful landmarks are `0x4C74800` for global reset/status registers and `0x4C74B00+` for per-instance clock/reset control. Compare repeated instance ranges against `gaudi2.h` engine-count macros before writing loops.
