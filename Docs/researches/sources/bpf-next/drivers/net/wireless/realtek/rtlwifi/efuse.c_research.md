# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/efuse.c

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/efuse.c`
- Purpose: efuse/eeprom shadow-map handling, programming/readback state machines, hardware info extraction, and firmware block/page write helpers.
- Important symbols/configuration: `efuse_ops`; low-level byte accessors (`efuse_read_1byte`, `efuse_write_1byte`, `efuse_one_byte_read/write`); shadow APIs (`efuse_shadow_read/write/update`); packetized programming helpers (`efuse_pg_packet_read/write`, `enable_efuse_data_write`); power gating `efuse_power_switch()`; `rtl_get_hwinfo()`; firmware transfer helpers `rtl_fw_block_write()`, `rtl_fw_page_write()`, `rtl_fill_dummy()`.
- Dependencies: per-chip register map indices from `rtlpriv->cfg->maps`, `rtl_efuse` state, PCI-only hardware info path in `rtl_get_hwinfo()`, exported IO helpers, and debug macros.
- Integration role: converts physical efuse contents into the driver’s shadow maps and canonical hardware identity/config, then exposes generic read/write ops to the rest of rtlwifi.
- Risks: programming flow is complex and highly stateful; many loops poll hardware with fixed retry counts; `efuse_pg_packet_write()` uses a `static int repeat_times`, so retries persist across calls unless reset elsewhere; firmware writes depend on bus type and fixed `START_ADDRESS`.
- Study notes: distinguish three layers: raw efuse byte I/O, logical packetized map parsing/programming, and higher-level shadow-map/hwinfo use. `rtl_get_hwinfo()` is the consumer most other code cares about.
