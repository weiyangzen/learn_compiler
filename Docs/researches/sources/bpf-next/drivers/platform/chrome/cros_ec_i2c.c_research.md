# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_i2c.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_i2c.c`
I2C transport for the ChromeOS EC, supporting both packet protocol v3 and older byte-level protocol. Important symbols are the I2C-specific request/response wrappers, `cros_ec_pkt_xfer_i2c()`, `cros_ec_cmd_xfer_i2c()`, and `cros_ec_i2c_probe()`. It integrates the generic `cros_ec_device` with I2C, ACPI/OF matching, and PM wrappers. Risks/study notes: `cros_ec_pkt_xfer_i2c()` temporarily increments `ec_dev->dout` before `cros_ec_prepare_tx()` but does not restore it on error, which can corrupt later transfers; v2 path allocates per-transfer buffers while v3 reuses shared buffers.
