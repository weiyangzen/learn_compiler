# Research: sources/bpf-next/drivers/iio/chemical/mhz19b.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/mhz19b.c`
Serdev-based direct-mode CO2 driver for the MH-Z19B, plus sysfs calibration controls for ABC logic and zero/span calibration. Important symbols are the 9-byte command protocol, `mhz19b_get_checksum()`, `mhz19b_serdev_cmd()`, and attributes `calibration_auto_enable` / `calibration_forced_value`. Integration role is a UART-framed IIO concentration sensor; risks include simplistic receive buffering that assumes exactly one full 9-byte response sequence, lack of stronger framing recovery, and calibration commands depending on out-of-band environmental preconditions only documented in comments.
