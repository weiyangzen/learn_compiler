# Research: sources/bpf-next/drivers/iio/buffer/Makefile

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/buffer/Makefile`
Build wiring for the buffer subsystem. Each object is directly tied to one config symbol, and ordering is alphabetical as the comment requires. Integration role is simple but important: it separates callback, DMA, DMAengine, hardware-consumer, triggered-buffer, and kfifo implementations into independently linkable modules.
