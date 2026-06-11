# Research: sources/bpf-next/include/uapi/linux/virtio_spi.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_spi.h`
Purpose: virtio SPI adapter ABI for controller capabilities and per-transfer descriptors/results. Important symbols are mode bits (`CPHA`, `CPOL`, `CS_HIGH`, `LSB_FIRST`, `LOOP`), `struct virtio_spi_config`, bus-width support masks, `struct spi_transfer_head`, and `struct spi_transfer_result`. Dependencies: `types.h`, `virtio_config.h`, `virtio_ids.h`, `virtio_types.h`; integration role is config-space capabilities plus per-transfer virtqueue metadata. Risks: capability fields are bit-encoded policy, transfer head has many timing parameters, and the include guard name typo (`_LINUX_VIRTIO_VIRTIO_SPI_H`) is harmless but notable.
