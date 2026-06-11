# Research: sources/bpf-next/drivers/i2c/busses/i2c-aspeed.c

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-aspeed.c`
Purpose: full-featured Aspeed I2C bus driver for AST24xx/25xx/26xx. It supports master transfers, optional slave mode, interrupt-driven state machines, bus recovery, reset/timing setup, and OF-based instantiation.

Important symbols: `struct aspeed_i2c_bus`, master/slave state enums, `aspeed_i2c_master_irq()`, optional `aspeed_i2c_slave_irq()`, recovery/reset helpers, clock-divider calculation helpers, and `aspeed_i2c_probe_bus()`. Dependencies: MMIO, reset controller, parent clock rate, OF match data for generation-specific timing, completion/spinlock synchronization, and I2C core slave/master APIs. Integration role: substantial SoC controller implementation rather than a thin wrapper; it directly models hardware state transitions and exposes both master and slave operations. Risks/study notes: master and slave IRQ handling can interleave, including a `MASTER_PENDING` state to defer master commands during slave activity; timeout handling may reset hardware; divider computation clamps when requested frequency exceeds hardware range, which can silently alter actual bus timing.
