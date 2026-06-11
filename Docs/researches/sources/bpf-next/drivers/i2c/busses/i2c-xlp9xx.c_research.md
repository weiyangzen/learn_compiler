# Research: sources/bpf-next/drivers/i2c/busses/i2c-xlp9xx.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-xlp9xx.c`
- Purpose: Broadcom XLP9xx/5xx I2C bus controller driver with FIFO-based master transfers and SMBus block-read length handling.
- Important symbols/config: controller register map (`XLP9XX_I2C_*`), FIFO size 128, timeout constants, interrupt mask bits, and SMBus alert support via `i2c_new_smbus_alert_device()`.
- Dependencies: platform/MMIO/IRQ/optional clock/device property, ACPI companion linkage, and completion-driven interrupt handling.
- Integration role: `probe()` maps MMIO, obtains primary IRQ and optional SMBAlert IRQ, chooses bus frequency from property/default, initializes hardware, requests IRQ, registers the adapter, and optionally instantiates an ARA client.
- Risks: receive-length (`I2C_M_RECV_LEN`) logic dynamically rewrites controller receive length after seeing the first byte; bugs here could over/under-read FIFO contents. Bus-busy recovery is a full controller reinit.
- Study notes: transfer setup is centralized in `xlp9xx_i2c_xfer_msg()`, with RX/TX FIFO maintenance split into `xlp9xx_i2c_fill_tx_fifo()` and `xlp9xx_i2c_drain_rx_fifo()`.
