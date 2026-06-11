# Research: sources/bpf-next/drivers/mfd/stw481x.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/stw481x.c`
**Purpose:** STw4810/4811 PMIC core that reads OTP-like power-control registers, logs startup voltage configuration, and exposes a single regulator child. **Key symbols:** `stw481x_get_pctl_reg()`, `stw481x_startup()`, fixed child array `stw481x_cells`, simple 8-bit regmap. **Dependencies/integration:** I2C/regmap parent; child gets the whole `struct stw481x` as platform data. **Risks/study notes:** power-control register access is indirect and self-verified by rereading encoded address bits, so failures show up as `-EIO`; most logic is informational startup decode rather than ongoing runtime management.
