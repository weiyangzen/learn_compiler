# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_i2c.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_i2c.c`
- Purpose: exposes the HDMI DDC engine as a Linux `i2c_adapter`, using hardware transaction registers rather than bit-banging.
- Important symbols: `struct hdmi_i2c_adapter`, `init_ddc()`, `ddc_clear_irq()`, `sw_done()`, and `msm_hdmi_i2c_xfer()` which translates up to four `i2c_msg`s into HDMI DDC FIFO/transaction programming.
- Dependencies: HDMI DDC registers, runtime PM, waitqueues, and Linux I2C core.
- Integration role: shared DDC transport for EDID and other HDMI sideband reads, and also indirectly used by HDCP helper logic through `hdmi->i2c`.
- Risks: `num` is silently clamped to `MAX_TRANSACTIONS` (`4`); callers asking for more may see partial completion semantics. Return value is `i` on success, so NACK handling inside the readback loop can surface as a short transfer rather than a hard error. Timeout diagnostics depend on SW-done IRQ state, not only transaction status.
- Study notes: address phase is encoded as data bytes in the DDC FIFO. For reads, the controller records result bytes internally and the driver replays them through `REG_HDMI_DDC_DATA` using saved indices.
