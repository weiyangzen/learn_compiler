# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-i2c.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-i2c.c`
- Purpose: custom I2C master implementation for FPGA-hosted I2C controllers on Cobalt.
- Important symbols: `struct cobalt_i2c_regs` models the core register layout; `cobalt_tx_bytes()`/`cobalt_rx_bytes()` perform polling transfers; `cobalt_stop()` works around broken hardware STOP timing; `cobalt_xfer()` implements Linux `master_xfer`; `cobalt_i2c_init()` resets/programs each controller, creates `i2c_adapter`s; `cobalt_i2c_exit()` removes them.
- Dependencies: Linux I2C core and BAR1 MMIO.
- Integration role: all HDMI receiver/transmitter subdevice attachment depends on these adapters.
- Risks: `cobalt_i2c_init()` returns immediately on first timeout/add-adapter failure when `cobalt_ignore_err` is set, potentially skipping later adapters; exit logs use `cobalt_err` for normal unregisters; heavy polling with jiffies timeouts may be fragile under load.
- Study notes: this is not bit-banging despite `I2C_ALGOBIT` being selected elsewhere; it drives a small hardware I2C core directly.
