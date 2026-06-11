# Research: sources/bpf-next/tools/iio/iio_generic_buffer.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/iio/iio_generic_buffer.c`
- General IIO buffer reader and sample decoder. It discovers enabled channels, optionally auto-enables them, selects/configures a trigger and buffer length, gets a per-buffer fd via `IIO_BUFFER_GET_FD_IOCTL`, then decodes each scan according to channel type metadata.
- Important symbols: `size_from_channelarray()`, `print{1,2,4,8}byte()`, `process_scan()`, `enable_disable_all_channels()`, `cleanup()`, and the main trigger/buffer setup flow. Dependencies are `iio_utils.h`, `/sys/bus/iio/devices`, `/dev/iio:deviceN`, and `linux/iio/buffer.h`.
- Risks/study notes: scan alignment/padding logic is central; it computes per-channel offsets and end padding so each sample matches kernel buffer layout. Cleanup paths matter because this tool mutates triggers, channel enables, and buffer enable state.
