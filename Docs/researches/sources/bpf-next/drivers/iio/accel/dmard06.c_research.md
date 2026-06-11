# Research: sources/bpf-next/drivers/iio/accel/dmard06.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/dmard06.c`
Minimal I2C driver for Domintech DMARD05/06/07 accelerometers with an added temperature channel. It detects one of three chip IDs, exposes single-byte signed accel/temp reads, adjusts interpretation for DMARD06 vs DMARD05/07, and uses fixed micro-scale constants plus a fixed temperature offset. Dependencies are SMBus byte access, IIO direct mode, and optional OF/PM sleep support. Integration role: registers one common channel layout and relies on the detected chip ID to choose scaling and decode behavior. Risks/study notes: the driver never programs the normal mode at probe time, only on resume; raw semantics differ materially by chip ID; and temperature scaling is implicit in the decode path rather than surfaced as a scale attribute.
