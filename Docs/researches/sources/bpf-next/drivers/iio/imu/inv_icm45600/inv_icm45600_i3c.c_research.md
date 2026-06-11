# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_i3c.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_i3c.c`
I3C transport binding that differs from I2C/SPI by probing chip variant via runtime `WHOAMI` rather than static match data. Important symbols are the generic I3C ID table, the `i3c_chip_info[]` lookup list, and `inv_icm45600_i3c_probe()`; integration uses `reset=false` in core probe, so study should confirm that skipping reset and relying on pre-read `WHOAMI` is correct for all I3C-attached parts.
