# Research: sources/bpf-next/include/linux/iio/consumer.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/consumer.h`
- Purpose: in-kernel consumer API for IIO channels and callback buffers.
- Important symbols: `struct iio_channel`, the family of `iio_channel_get*()` / `release*()` APIs, callback-buffer APIs, channel read/write helpers for raw/processed/attributes/ext_info/labels, availability queries, conversion/scaling helpers, and type queries.
- Dependencies/integration: depends on IIO core/types, fwnodes, and callback-buffer infrastructure. This is the main consumer-facing API for non-IIO drivers.
- Risks: read helpers may return different `IIO_VAL_*` encodings depending on attribute semantics, so callers must handle typed values correctly. Channel arrays from `_get_all()` are null-terminated, not length-tagged.
- Study notes: split the API into acquisition, one-shot read/write, callback-buffer streaming, and metadata/ext_info access.
