# Research: sources/bpf-next/drivers/nfc/s3fwrn5/i2c.c

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/i2c.c`
Purpose: I2C PHY for S3FWRN5, handling GPIO/clock setup, transport reads/writes, IRQ-driven receive, and hookup to the shared core.

Important symbols/configuration: `struct s3fwrn5_i2c_phy`, bus ops in `i2c_phy_ops`, retry-on-`-EREMOTEIO` write path, mode-sensitive receive parsing in `s3fwrn5_i2c_read`, and GPIO names `"en"`/`"wake"`.

Dependencies/integration: depends on `phy_common` helpers for power/mode/wake, `s3fwrn5_probe/remove` for NCI registration, optional input clock via `devm_clk_get_optional_enabled`, and threaded IRQ delivery.

Risks/study notes: header parsing switches between NCI and firmware header sizes based on current mode; a stale mode can mis-parse input length. IRQ handler ignores read return codes beyond invoking read, so transport errors are not escalated aggressively.
