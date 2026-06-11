# Research: sources/bpf-next/include/uapi/linux/virtio_i2c.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_i2c.h`
Purpose: UAPI for virtio I2C adapter request/response headers. Key ABI is `struct virtio_i2c_out_hdr` (`addr`, padded `flags`) plus `struct virtio_i2c_in_hdr` (`status`), with feature bit `VIRTIO_I2C_F_ZERO_LENGTH_REQUEST` and per-message flags `VIRTIO_I2C_FLAGS_FAIL_NEXT`/`VIRTIO_I2C_FLAGS_M_RD`. Dependencies are `linux/const.h` and `linux/types.h`; integration role is frontend/backend agreement for virtqueue payload layout. Risk/study note: little-endian fields and flag semantics are the whole contract here; zero-length request support must be feature-gated.
