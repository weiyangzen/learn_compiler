# Research: sources/bpf-next/drivers/iio/chemical/sps30_serial.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/sps30_serial.c`
Serdev binding for SPS30, implementing framed serial protocol with byte stuffing, checksum validation, and asynchronous frame assembly before forwarding ops to the shared core. Important pieces are `struct sps30_serial_priv`, frame helpers (`sps30_serial_put_byte/get_byte/prep_frame/calc_chksum`), `sps30_serial_command()`, `sps30_serial_receive_buf()`, and `sps30_serial_ops`. Dependencies are serdev, completions, the shared core, and a strict frame format with SOF/EOF `0x7e`. Study notes: the receiver unescapes on the fly and marks completion at EOF; empty read-measure frames are interpreted as “not ready” and mapped to `-ETIMEDOUT`.
