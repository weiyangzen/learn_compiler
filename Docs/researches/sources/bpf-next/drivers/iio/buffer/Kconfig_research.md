# Research: sources/bpf-next/drivers/iio/buffer/Kconfig

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/buffer/Kconfig`
Kconfig menu for generic IIO buffering infrastructure. Key symbols are `IIO_BUFFER_CB`, `IIO_BUFFER_DMA`, `IIO_BUFFER_DMAENGINE`, `IIO_BUFFER_HW_CONSUMER`, `IIO_KFIFO_BUF`, and `IIO_TRIGGERED_BUFFER`, with only `DMAENGINE` and `TRIGGERED_BUFFER` selecting their lower layers automatically. Integration-wise this is the feature gate controlling which generic buffer implementations drivers may depend on; study note is that several sensor drivers later in the manifest select `IIO_BUFFER`/`IIO_TRIGGERED_BUFFER`, so these symbols form shared infrastructure rather than device logic.
