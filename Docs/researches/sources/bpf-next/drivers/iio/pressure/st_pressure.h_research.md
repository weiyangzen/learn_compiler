# Research: sources/bpf-next/drivers/iio/pressure/st_pressure.h

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/st_pressure.h`
- Purpose: Shared declarations for STMicroelectronics pressure drivers.
- Key symbols: `enum st_press_type`, canonical device-name macros, `default_press_pdata`, and buffer/trigger declarations guarded by `CONFIG_IIO_BUFFER`.
- Dependencies/integration: built on top of the common `st_sensors` framework rather than standalone bus logic.
- Risks/study notes: `default_press_pdata` forces DRDY on INT1 when platform data is absent and the sensor supports DRDY.
