# Research: sources/bpf-next/drivers/mfd/rsmu_spi.c

Source group: `group-002294-219981960cd5`
Grouped report: `Docs/researches/groups/group-002294-219981960cd5_research.md`

## `sources/bpf-next/drivers/mfd/rsmu_spi.c`
- Purpose: SPI transport and regmap backend for CM and SABRE Renesas SMU devices.
- Important symbols/config:
  - Uses 1-byte offset addressing plus page register writes; `RSMU_CM_PAGE_ADDR`, `RSMU_SABRE_PAGE_ADDR`, `RSMU_PAGE_MASK`, `RSMU_ADDR_MASK`.
  - `rsmu_read_device()` implements SPI read semantics where the first returned byte is dummy and must be discarded.
  - `rsmu_write_page_register()` varies format by `rsmu->type`: 4-byte CM page payload vs 1-byte SABRE page payload.
- Dependencies/integration:
  - Probe only supports `RSMU_CM` and `RSMU_SABRE`, not `RSMU_SL`.
  - Uses custom `devm_regmap_init()` with transport callbacks, then calls `rsmu_core_init()`.
- Risks:
  - Like I2C CM transport, page caching in `rsmu->page` assumes serialized access through the same driver.
  - `rsmu_sabre_regmap_config` on SPI uses custom `reg_read`/`reg_write` rather than the I2C range-window regmap approach, so SABRE behavior differs by transport.
- Study notes: Compare this file with `rsmu_i2c.c` to see the same logical register model expressed through different bus mechanics.
