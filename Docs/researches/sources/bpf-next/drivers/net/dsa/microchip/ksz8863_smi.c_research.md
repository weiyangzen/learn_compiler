# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz8863_smi.c

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz8863_smi.c`
- Purpose: transport driver for KSZ8863/KSZ8873 over Microchip SMI, implemented as MDIO-framed register access.
- Important symbols:
  - Custom regmap read/write callbacks synthesize SMI frames using raw `__mdiobus_read/write()` under nested `mdio_lock`.
  - Three regmap configurations (`8/16/32-bit`) share the same transport but differ in value formatting/endian.
  - OF matches `"microchip,ksz8863"` and `"microchip,ksz8873"`.
- Dependencies/integration:
  - Uses `ksz_switch_alloc()` and `ksz_switch_register()` from the shared Microchip layer, and injects chip-specific regmap access tables from `device_get_match_data()`.
  - Stores the resulting `ksz_device` in `dev_set_drvdata()`.
- Risks:
  - The write callback treats the payload buffer as `u32 reg` followed by bytes; correctness depends on regmap’s packed buffer layout matching this expectation.
  - Uses raw `__mdiobus_*` calls, so locking discipline must stay correct.
- Study notes:
  - This file is transport glue only; chip behavior is in `ksz8.c` plus shared KSZ common code.
