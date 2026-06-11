# Research: sources/bpf-next/drivers/i2c/busses/i2c-hix5hd2.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-hix5hd2.c`
- Purpose: HiSilicon hix5hd2 I2C master driver with interrupt-driven byte sequencing and runtime PM.
- Key symbols: `struct hix5hd2_i2c_priv` holds current `i2c_msg`, completion, state machine (`INIT/RW/SND_STOP/RW_SUCCESS/RW_ERR`), clock, spinlock, transfer counters, configured bus frequency, and runtime PM device state.
- Flow/dependencies: `hix5hd2_i2c_xfer()` runtime-resumes the device, then sends each message through `hix5hd2_i2c_xfer_msg()`; IRQ handler advances read/write byte-by-byte, handles ACK/arbitration errors, optionally emits STOP, then completes; clock rate programming is done in `hix5hd2_i2c_drv_setrate()`.
- Risks/study notes: probe prints `dev_warn(priv->dev, ...)` in the clock-frequency clamp path before `priv->dev` is assigned, which is an obvious review hotspot; recovery is brute-force (`clk_disable_unprepare`, sleep, re-enable, re-init); functionality excludes SMBus quick.
