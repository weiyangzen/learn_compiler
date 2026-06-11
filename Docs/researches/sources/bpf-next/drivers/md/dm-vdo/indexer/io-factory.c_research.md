# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/io-factory.c

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/io-factory.c`
- Purpose: low-level block-device I/O wrapper around `dm_bufio`, with refcounted factory ownership plus sequential buffered reader/writer helpers for contiguous index regions.
- Dependencies and integration: uses kernel block-device APIs and `dm_bufio`; exported flows are `uds_make_io_factory()`, `uds_make_bufio()`, `uds_make_buffered_reader()/writer()`, read/write/flush helpers, and storage replacement. `index-layout` is the main consumer.
- Risks/study notes: writer flushes zero-fill partially used blocks and defers dirty-buffer sync to destruction; error state sticks in `buffered_writer.error`. Reader/writer limits are block-count based, so region sizing bugs in higher layers turn into `UDS_OUT_OF_RANGE`.
