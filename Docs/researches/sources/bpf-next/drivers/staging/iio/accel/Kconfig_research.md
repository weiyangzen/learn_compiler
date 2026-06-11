# Research: sources/bpf-next/drivers/staging/iio/accel/Kconfig

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/iio/accel/Kconfig`
- Purpose: defines the staging accelerometer/inclinometer option for ADIS16203.
- Key symbols/config: `CONFIG_ADIS16203` tristate; depends on `SPI`; selects `IIO_ADIS_LIB` and buffered support conditionally.
- Dependencies/integration: ties this driver into generic ADIS support in the IIO stack.
- Risks/study notes: only one driver is exposed in this submenu.
