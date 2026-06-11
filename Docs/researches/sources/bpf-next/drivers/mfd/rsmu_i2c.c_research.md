# Research: sources/bpf-next/drivers/mfd/rsmu_i2c.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/rsmu_i2c.c`
- Purpose: I2C transport and regmap backend for Renesas SMU devices across three addressing models: CM, SABRE, and SL.
- Important symbols/config:
  - CM uses custom 32-bit logical addresses with page register `RSMU_CM_PAGE_ADDR`; SABRE uses regmap range windows via `rsmu_sabre_range_cfg`; SL uses plain 16-bit big-endian register addresses.
  - `rsmu_write_page_register()` caches `rsmu->page` and updates the device page register only when needed.
  - Separate read/write helpers exist for raw I2C and SMBus block transfers.
- Dependencies/integration:
  - Probe chooses regmap config from device ID, not OF match data.
  - CM uses `devm_regmap_init(..., NULL, client, cfg)` because reads/writes are fully custom; SABRE/SL use standard `devm_regmap_init_i2c`.
  - Successful probe hands off to `rsmu_core_init()`.
- Risks:
  - Page caching is stateful; correctness depends on all register access flowing through this regmap.
  - `rsmu_i2c_write_device()` only rejects writes above `RSMU_MAX_WRITE_COUNT`; short writes from `i2c_master_send()` are not explicitly checked against expected length.
  - CM and SABRE use different page/address masks; mixing assumptions across device types would be easy to break.
- Study notes: This is the key file for understanding transport quirks; the regmap config selection in probe explains most behavior.
