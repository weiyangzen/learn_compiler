# Research: sources/bpf-next/drivers/media/tuners/tda18271-common.c

Source group: `group-002241-0395c63f27cb`
Grouped report: `Docs/researches/groups/group-002241-0395c63f27cb_research.md`

## `sources/bpf-next/drivers/media/tuners/tda18271-common.c`
Purpose: low-level support for TDA18271 register I/O, initialization, standby control, PLL/filter calculations, and debug printing. Important symbols: `tda18271_i2c_gate_ctrl()` multiplexes between analog and digital demod I2C gates based on mode/gate policy; `tda18271_read_regs()/read_extended()/write_regs()` implement cached register synchronization, including chunked writes and explicit I2C bus locking during sensitive sequences; `tda18271_init_regs()` performs full hardware register bring-up plus image-rejection calibration; `tda18271_calc_*()` helpers populate cached register bytes from lookup tables. Dependencies/integration: tightly coupled to `tda18271_priv.h` structures and the maps module, and called by frontend-facing logic in `tda18271-fe.c`. Risks: write-only register caching is manual and easy to desynchronize; many init steps ignore return values inside `tda18271_init_regs()`; `BUG_ON` usage makes malformed internal calls fatal. Study notes: this file contains the hardware-sequencing core; the FE file mainly chooses when to invoke it.
