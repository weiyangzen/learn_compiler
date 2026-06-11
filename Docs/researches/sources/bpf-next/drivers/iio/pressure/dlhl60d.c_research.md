# Research: sources/bpf-next/drivers/iio/pressure/dlhl60d.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/dlhl60d.c`
Purpose: I2C driver for All Sensors DLH-series low-voltage digital pressure sensors with direct and buffered capture paths. Important symbols/config: `DLH_START_SINGLE`, `dlh_info` per-model full-scale/offset constants, `dlh_start_capture_and_read()`, and scale/offset formulas that convert 24-bit raw values into IIO pressure/temperature units. Integration role: uses optional IRQ completion for end-of-conversion and `devm_iio_triggered_buffer_setup()` for buffered reads. Risks/study notes: non-IRQ mode busy-waits with `mdelay(5)`, status validation accepts only `0x40`, and buffered packing copies 3-byte sensor fields into 32-bit scan elements, so scan-type/endian interpretation matters.
