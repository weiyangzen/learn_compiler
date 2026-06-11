# Research: sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_buffer.c

Source group: `group-001950-3346f710a5a4`
Grouped report: `Docs/researches/groups/group-001950-3346f710a5a4_research.md`

## `sources/bpf-next/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_buffer.c`
Purpose: FIFO/buffer engine for LSM6DSx, handling both legacy pattern FIFOs and newer tagged FIFOs, plus watermark/decimator management. Key logic sits in `st_lsm6dsx_update_decimators()`, `st_lsm6dsx_update_fifo()`, `st_lsm6dsx_read_fifo()`, `st_lsm6dsx_read_tagged_fifo()`, and watermark sysfs handling for `hwfifo_odr`. Dependencies are the settings tables from the header, IIO kfifo buffer helpers, and sensor-hub/ext-sensor presence; integration role is to bridge hardware FIFO layouts into per-sensor IIO pushes with corrected timestamps. Risks/study notes: FIFO parsing is highly format-specific, timestamp reset heuristics differ between 24-bit and 32-bit timestamped parts, discard counts depend on ODR and `drdy_mask` support, and external sensors are folded into FIFO patterns only when configured.
