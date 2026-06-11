# Research: sources/bpf-next/drivers/mfd/stmfx.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/stmfx.c`
**Purpose:** core driver for STMFX multifunction expander, covering regmap, function enable/disable policy, nested IRQ domain, power regulator handling, suspend/resume state restore, and three child cells. **Key symbols:** exported `stmfx_function_enable()` / `...disable()`, IRQ domain ops and threaded handler, `stmfx_chip_init/reset/exit`, `stmfx_cells`. **Dependencies/integration:** I2C + regmap + optional `vdd` regulator; children get per-function IRQ resources and use the shared IRQ domain. **Risks/study notes:** function-enable logic encodes firmware conflicts between GPIO/ALTGPIO/TS/IDD and refuses unsafe combinations; suspend fully powers the chip off if `vdd` exists, so resume must reset and replay saved control/IRQ registers.
