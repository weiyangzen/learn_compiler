# Research: sources/bpf-next/drivers/nfc/nfcmrvl/i2c.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nfcmrvl/i2c.c`
- Purpose: I2C transport implementation for Marvell NCI devices.
- Important symbols: `struct nfcmrvl_i2c_drv_data`, `nfcmrvl_i2c_read()`, threaded IRQ handler `nfcmrvl_i2c_int_irq_thread_fn()`, and `i2c_ops`.
- Dependencies: Linux I2C and IRQ APIs, NCI header definitions, and the common Marvell core via `nfcmrvl_nci_register_dev()` / `nfcmrvl_nci_recv_frame()`.
- Integration role: exposes open/close/send/update_config callbacks to the common core, parses DT IRQ polarity (`i2c-int-falling`), and marks `support_fw_dnld = true`.
- Risks: `nci_update_config` is a no-op, so firmware HI-config updates do not alter host-side I2C behavior. RX trusts `nci_hdr.plen` once the 3-byte header is read. Fatal `-EREMOTEIO` is sticky through `NFCMRVL_PHY_ERROR`.
- Study notes: send retries once after `-EREMOTEIO`, assuming the chip may have been asleep. This transport has no explicit power sequencing beyond the optional reset GPIO managed in common code.
