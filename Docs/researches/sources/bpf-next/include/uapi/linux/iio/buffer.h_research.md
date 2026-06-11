# Research: sources/bpf-next/include/uapi/linux/iio/buffer.h

Source group: `group-003872-abd30db8756d`
Grouped report: `Docs/researches/groups/group-003872-abd30db8756d_research.md`

## `sources/bpf-next/include/uapi/linux/iio/buffer.h`
- Purpose: Industrial I/O buffer DMABUF and ioctl interface.
- Important symbols: `IIO_BUFFER_DMABUF_CYCLIC`, `struct iio_dmabuf`, ioctls `IIO_BUFFER_GET_FD_IOCTL`, `IIO_BUFFER_DMABUF_ATTACH_IOCTL`, `...DETACH...`, `...ENQUEUE...`.
- Dependencies/integration: depends on `linux/types.h`; bridges IIO buffer devices with generic DMABUF sharing.
- Risks: `bytes_used` is a 64-bit userspace-provided contract; supported flags mask is explicit and should be validated by userspace.
- Study notes: small focused ABI: obtain buffer FD, attach/detach external DMABUF, enqueue transfers.
