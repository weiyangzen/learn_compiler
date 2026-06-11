# Research: sources/bpf-next/drivers/i2c/busses/i2c-iop3xx.h

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-iop3xx.h`
- Purpose: private register map, bit definitions, error codes, offsets, and per-adapter data structure for `i2c-iop3xx.c`.
- Important symbols/config: control/status bits (`IOP3XX_ICR_*`, `IOP3XX_ISR_*`), offsets (`CR_OFFSET`..`BMR_OFFSET`), fixed IO window size, synthetic error bases (`I2C_ERR_BERR`, `I2C_ERR_ALD`), and `struct i2c_algo_iop3xx_data`.
- Dependencies/integration: consumed directly by the C driver; GPIO fields in the struct match the enable-sequence workaround described in comments.
- Risks/study notes: comments encode hardware behavior that is easy to miss in code review, especially GPOD clearing before enable and the meaning of `GCD`; the custom negative error scheme is local to this driver and not generic Linux errno.
