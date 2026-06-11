# Research: sources/bpf-next/drivers/spi/spi-virtio.c

Source group: `group-003312-7ab29a46300f`
Grouped report: `Docs/researches/groups/group-003312-7ab29a46300f_research.md`

## `sources/bpf-next/drivers/spi/spi-virtio.c`
- Purpose: virtio frontend SPI master that packages each SPI transfer into a virtqueue request described by `struct spi_transfer_head`/`spi_transfer_result` from `virtio_spi.h`.
- Important symbols/config: `struct virtio_spi_req` holds one synchronous request plus completion and payload pointers; `struct virtio_spi_priv` stores virtqueue and copied config-space capabilities (`mode_func_supported`, `max_freq_hz`); `VIRTIO_SPI_MODE_MASK` limits mode bits forwarded from the SPI core.
- Transfer path: `virtio_spi_transfer_one()` allocates one request, fills transfer metadata, converts Linux delays via `virtio_spi_set_delays()`, builds up to four scatterlists (head, optional TX payload, optional RX payload, result), submits with `virtqueue_add_sgs()`, kicks, then waits synchronously for `virtio_spi_msg_done()`.
- Dependencies/integration: virtio device config reads (`virtio_cread*`), a single virtqueue `"spi-rq"`, SPI core `transfer_one`, PM freeze/restore hooks that suspend the SPI controller then tear down/recreate virtqueues.
- Risks: only one transfer is allowed in flight and the implementation blocks per transfer; restore re-creates virtqueues but does not re-read config space, assuming capabilities are stable; error mapping is coarse (`PARAM_ERR` -> `-EINVAL`, everything else -> `-EIO`).
- Study notes: `virtio_spi_read_config()` translates virtio capability bits into `spi_controller` capability flags, including multi-bit TX/RX modes and `bits_per_word_mask`; the delay conversion code is one of the few places where Linux SPI timing semantics are explicitly mapped to a transport ABI.
