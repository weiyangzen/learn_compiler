# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-i2c.c

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-i2c.c`
- Purpose: custom interrupt-driven I2C master for the SOLO6x10 controller, plus byte helpers for Techwell/SAA access.
- Important symbols/config:
  - File-level comment explicitly says the implementation is architecturally wrong for shared bus hardware.
  - `solo_i2c_start()`, `solo_i2c_handle_read()`, `solo_i2c_handle_write()`, and `solo_i2c_isr()` implement the bus state machine using `solo_dev->{i2c_state,i2c_msg,i2c_msg_num,i2c_msg_ptr}`.
  - `solo_i2c_master_xfer()` serializes all activity with `i2c_mutex`, enables `SOLO_IRQ_IIC`, kicks the state machine, then sleeps on `i2c_wait`.
- Dependencies/integration:
  - Registers two Linux `i2c_adapter`s even though both funnel into the same hardware engine.
  - Used by Techwell and SAA configuration code through `solo_i2c_readbyte()` / `solo_i2c_writebyte()`.
- Risks:
  - The top comment is the main warning: the controller handles one I2C event at a time, but the logical design still exposes multiple adapters.
  - `solo_i2c_readbyte()` and `solo_i2c_writebyte()` ignore `i2c_transfer()` return values.
  - If the adapter lookup fails in `solo_i2c_master_xfer()`, it returns `num`, which looks like success rather than an error.
  - Timeout/signal handling returns “messages completed” rather than a specific failure code.
- Study notes:
  - `SOLO_IIC_CH_SET(solo_dev->i2c_id)` multiplexes the logical adapter into one controller.
  - `solo_i2c_stop()` both disables the IRQ and wakes the sleeping transfer thread.
