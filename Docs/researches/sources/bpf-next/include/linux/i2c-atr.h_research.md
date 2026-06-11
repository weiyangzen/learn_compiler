# Research: sources/bpf-next/include/linux/i2c-atr.h

Source group: `group-003762-005a6a124636`
Grouped report: `Docs/researches/groups/group-003762-005a6a124636_research.md`

## `sources/bpf-next/include/linux/i2c-atr.h`
Purpose: helper API for I2C Address Translator devices that create downstream buses and assign address aliases. Important symbols: ATR flags (`I2C_ATR_F_STATIC`, `I2C_ATR_F_PASSTHROUGH`), `struct i2c_atr_ops`, `i2c_atr_adap_desc`, lifecycle calls (`i2c_atr_new/delete`, `i2c_atr_add_adapter/del_adapter`), and driver-data accessors. Dependencies/integration: builds on I2C adapters, child-bus creation, and firmware nodes; intended for drivers whose hardware remaps downstream device addresses into alias pools. Risks/study notes: alias pool ownership can be global or per-adapter; dynamic vs static mapping changes when attach/detach callbacks fire and how large the pool must be; actual mapping policy is delegated to driver callbacks.
