# Research: sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_buffer.c

Source group: `group-001949-26f166870b9f`
Grouped report: `Docs/researches/groups/group-001949-26f166870b9f_research.md`

## `sources/bpf-next/drivers/iio/imu/inv_icm45600/inv_icm45600_buffer.c`
Central FIFO orchestration for ICM-456xx: packet decoding, effective FIFO period/watermark calculation, IIO buffer lifecycle hooks, FIFO reads/parsing, and flush support. Important pieces are `inv_icm45600_fifo_decode_packet()`, `inv_icm45600_buffer_set_fifo_en()`, watermark math in `inv_icm45600_buffer_update_watermark()`, and the `preenable/postenable/predisable/postdisable` ops; it integrates both accel and gyro IIO devices with shared hardware FIFO/timestamps, and the main risks to study are that `buffer_set_fifo_en()` appears to write a boolean into a two-bit sensor mask and that `buffer_fifo_read()` assumes a fixed two-sensor packet size while decode supports smaller one-sensor packets.
