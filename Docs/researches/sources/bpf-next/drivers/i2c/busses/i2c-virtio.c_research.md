# Research: sources/bpf-next/drivers/i2c/busses/i2c-virtio.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-virtio.c`
- Purpose: Virtio I2C adapter driver implementing Linux I2C transfers over a virtqueue according to the Virtio I2C spec.
- Important symbols/config: `struct virtio_i2c_req`, mandatory feature `VIRTIO_I2C_F_ZERO_LENGTH_REQUEST`, `virtio_i2c_prepare_reqs()`, and `VIRTIO_I2C_FLAGS_FAIL_NEXT` for multi-message failure semantics.
- Dependencies: virtio core/virtqueues, `linux/virtio_i2c.h`, I2C DMA-safe message buffer helpers, and ACPI companion propagation.
- Integration role: `probe()` validates the required feature, allocates driver state, sets up a single virtqueue, publishes an `i2c_adapter`, and tears queues down on remove/freeze.
- Risks: `out_hdr.flags` is ORed without visible per-request zeroing beyond `kzalloc`; partial queueing is explicitly tolerated by kicking the device to drain already-submitted messages before returning a partial count.
- Study notes: each I2C message becomes one virtqueue request with OUT header, optional data buffer, and IN status header; completion counts successful messages until the first wait/status failure.
