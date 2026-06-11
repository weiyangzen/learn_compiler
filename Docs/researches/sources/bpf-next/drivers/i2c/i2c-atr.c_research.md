# Research: sources/bpf-next/drivers/i2c/i2c-atr.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/i2c-atr.c`
- Purpose: Core library for I2C Address Translators, creating child adapters that rewrite client addresses to alias addresses on a parent bus.
- Important symbols/config: `struct i2c_atr`, `struct i2c_atr_chan`, alias-pool machinery, flags such as `I2C_ATR_F_STATIC` and `I2C_ATR_F_PASSTHROUGH`, and notifier-driven attach/detach of remote clients.
- Dependencies: I2C core, firmware-node properties (`i2c-alias-pool`, child `i2c-atr` nodes), bus notifier API, lockdep key registration, and caller-provided `i2c_atr_ops` implementing `attach_addr`/`detach_addr`.
- Integration role: `i2c_atr_new()` builds an ATR instance over a parent adapter, `i2c_atr_add_adapter()` publishes translated child buses, and transfer hooks rewrite addresses before calling `i2c_transfer()`/`i2c_smbus_xfer()` on the parent.
- Risks: alias replacement under pressure is LRU-like and can evict non-fixed mappings; correctness for multi-target transactions depends on the temporary `fixed` marking done in `i2c_atr_map_msgs()`.
- Study notes: understand three layers: alias pool allocation, per-channel address-to-alias list management, and transfer-time map/unmap of `struct i2c_msg.addr`.
