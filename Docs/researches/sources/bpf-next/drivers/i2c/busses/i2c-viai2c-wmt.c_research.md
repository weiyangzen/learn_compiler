# Research: sources/bpf-next/drivers/i2c/busses/i2c-viai2c-wmt.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-viai2c-wmt.c`
- Purpose: Wondermedia-specific frontend built on the VIAI2C common core.
- Important symbols/config: Wondermedia timing registers/values (`REG_TR`, `TR_STD`, `TR_HS`, `MCR_APB_166M`), `wmt_i2c_reset_hardware()`, and `wmt_i2c_algo` exposing `I2C_FUNC_NOSTART`.
- Dependencies: OF clock lookup and `clock-frequency`, common VIAI2C helpers, and a platform IRQ handler that interprets `VIAI2C_ISR_*`.
- Integration role: `probe()` creates common state, requests IRQ, gets/sets clock, chooses fast-mode based on DT, initializes adapter metadata, resets hardware, and registers the adapter.
- Risks: `wmt_i2c_reset_hardware()` enables the clock and leaves it enabled until remove/error cleanup; transfer semantics depend on Wondermedia-specific `CPU_RDY` handling in the common core.
- Study notes: the ISR is thin: clear status, translate NACK/timeout into errno, otherwise delegate byte progression to `viai2c_irq_xfer()`.
