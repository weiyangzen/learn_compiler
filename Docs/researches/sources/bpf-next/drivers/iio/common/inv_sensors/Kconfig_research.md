# Research: sources/bpf-next/drivers/iio/common/inv_sensors/Kconfig

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/inv_sensors/Kconfig`
Single tristate config gate for the InvenSense timestamp helper library. It is intentionally silent/no-prompt, implying selection by dependent drivers. Integration role is purely dependency wiring. Study note: presence as a standalone common module suggests multiple consumers outside this subset.
