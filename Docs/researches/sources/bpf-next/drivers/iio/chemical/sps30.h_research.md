# Research: sources/bpf-next/drivers/iio/chemical/sps30.h

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/sps30.h`
Shared interface for SPS30 transports. `struct sps30_ops` defines the transport ABI the core relies on, while `struct sps30_state` carries the mutex, device pointer, state flag, transport-private `priv`, and ops table. Integration role is central: both I2C and serial bindings pass an ops instance into `sps30_probe()`. Study note: `priv` exists specifically because serdev lacks an independent driver-data slot once IIO owns `dev->driver_data`.
