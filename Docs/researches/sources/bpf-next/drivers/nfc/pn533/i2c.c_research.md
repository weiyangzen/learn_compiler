# Research: sources/bpf-next/drivers/nfc/pn533/i2c.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/pn533/i2c.c`
- Purpose: I2C transport/PHY for PN532/PN533 devices using the shared PN533 core.
- Important symbols: `pn533_i2c_send_ack()`, `pn533_i2c_send_frame()`, `pn533_i2c_abort_cmd()`, `pn533_i2c_read()`, IRQ handler `pn533_i2c_irq_thread_fn()`, and `i2c_phy_ops`.
- Dependencies: I2C, interrupt handling, `pn53x_common_init()`, `pn533_finalize_setup()`, and NFC registration helpers.
- Integration role: implements the PN533 PHY contract, retries TX after `-EREMOTEIO`, reads a fixed upper-bound frame including the READY byte, and hands parsed frames to `pn533_recv_frame()`.
- Risks: RX always reads the maximum possible frame size in one transaction and only later trims using `rx_frame_size()`, so it assumes the device presents that much data. `hard_fault` is latched after remote I/O failure and future operations short-circuit.
- Study notes: the I2C IRQ is falling-edge, shared, and oneshot. This transport is instantiated specifically as `PN533_DEVICE_PN532` with no Type B protocols.
