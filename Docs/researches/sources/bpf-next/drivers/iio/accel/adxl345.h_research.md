# Research: sources/bpf-next/drivers/iio/accel/adxl345.h

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl345.h`
- Purpose: shared register/constant header for ADXL345/ADXL375.
- Important symbols/configuration: register map, FIFO/interrupt bits, ODR/range/power-format masks, device ID, scale constants `ADXL345_USCALE` and `ADXL375_USCALE`, `struct adxl345_chip_info`, `adxl345_is_volatile_reg()`, and `adxl345_core_probe()`.
- Dependencies/integration: shared core/transport contract for the ADXL345 family.
- Risks/study notes: the presence of both `ADXL345_USCALE` and `ADXL375_USCALE` signals a variant-specific scale ABI; the core must honor `chip_info->uscale` for ADXL375 to be correct.
