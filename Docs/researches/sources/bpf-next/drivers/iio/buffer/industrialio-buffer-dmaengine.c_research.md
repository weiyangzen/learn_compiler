# Research: sources/bpf-next/drivers/iio/buffer/industrialio-buffer-dmaengine.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/buffer/industrialio-buffer-dmaengine.c`
Bridges the generic DMA buffer queue to the DMAengine subsystem. Key pieces are `struct dmaengine_buffer`, `iio_dmaengine_buffer_submit_block()` choosing between scatter-gather DMABUFs and coherent fileio blocks, sysfs `length_align_bytes`, and setup helpers such as `iio_dmaengine_buffer_setup_ext()` and `devm_iio_dmaengine_buffer_setup_with_handle()`. Integration role is the reusable “real DMA” buffer implementation for converter drivers with DMAengine channels; risk areas are alignment/max segment handling, DMA residue accounting in the completion callback, and correct teardown ordering with channel release.
