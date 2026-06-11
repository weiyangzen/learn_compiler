# Research: sources/bpf-next/drivers/i2c/busses/i2c-sun6i-p2wi.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-sun6i-p2wi.c`
- Purpose: Allwinner P2WI bus driver for a PMIC-oriented two-wire protocol that resembles SMBus byte-data transactions but is not general I2C/SMBus.
- Important symbols/config: `struct p2wi` stores adapter/completion/IRQ/MMIO/clock/reset and an optional fixed target address; `p2wi_smbus_xfer()` supports only `I2C_FUNC_SMBUS_BYTE_DATA`, writes command/data registers, starts a transfer, waits for completion, and returns read data from `P2WI_DATA0`; probe validates `clock-frequency`, enforces at most one DT child, derives the single allowed `reg` address, programs the clock divider, and soft-resets the controller.
- Dependencies/integration: Uses platform resources, clock/reset frameworks, I2C core SMBus hooks, and DT compatible `"allwinner,sun6i-a31-p2wi"`.
- Risks/study notes: This adapter intentionally is not a general I2C bus: no address phase beyond a single target, no ACK-per-byte semantics, and only byte-data transfers. Timeout handling is implicit via wait-for-completion without an explicit timeout, so IRQ delivery is essential.
