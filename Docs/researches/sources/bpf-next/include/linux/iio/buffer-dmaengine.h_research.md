# Research: sources/bpf-next/include/linux/iio/buffer-dmaengine.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/buffer-dmaengine.h`
- Purpose: convenience API to instantiate IIO buffers backed by DMAEngine channels.
- Important symbols: `iio_dmaengine_buffer_setup_ext()`, `iio_dmaengine_buffer_teardown()`, `devm_iio_dmaengine_buffer_setup_*()`, and the default-direction macros.
- Dependencies/integration: bridges DMAEngine channels to the generic IIO buffer API.
- Risks: direction matters; the convenience macro defaults to input buffers, which is wrong for DAC/output devices unless the `_ext` variant is used.
- Study notes: thin setup layer on top of the heavier `buffer-dma.h` machinery.
