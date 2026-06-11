# Research: sources/bcc/src/cc/perf_reader.c

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/perf_reader.c`
- Purpose: userspace reader for perf-event mmap ring buffers used by BPF perf output.
- Important symbols: `perf_reader` struct, `perf_reader_new/free`, `perf_reader_mmap`, `perf_reader_event_read`, `perf_reader_poll`, `perf_reader_consume`. `parse_sw()` parses `PERF_RECORD_SAMPLE`; lost events trigger `lost_cb`.
- Dependencies/config: uses `perf_event_mmap_page`, `poll`, `mmap`, `ioctl`, Linux perf record layout, and callback typedefs from `libbpf.h`.
- Integration role: backing implementation for `bpf_open_perf_buffer[_opts]()` and Lua/C higher-level perf-buffer consumers.
- Risks: manual ring-buffer parsing and wraparound copying are correctness-sensitive. `rb_use_state`/`rb_read_tid` concurrency logic is minimal and assumes limited cross-thread interaction. Unknown record types are only logged, not surfaced.
