# Research: sources/bpf-next/tools/perf/util/lzma.c

Source group: `group-004556-6008f527a1d8`
Grouped report: `Docs/researches/groups/group-004556-6008f527a1d8_research.md`

## `sources/bpf-next/tools/perf/util/lzma.c`
- Purpose: `.xz`/LZMA decompression helpers for perf.
- Important symbols/config:
  - `BUFSIZE` is fixed at 8192 for both input and output buffers.
  - `lzma_decompress_stream_to_file()` streams from `FILE*` to an output fd using `lzma_stream_decoder()` and `lzma_code()`.
  - `lzma_decompress_to_file()` is the filename wrapper.
  - `lzma_is_compressed()` checks the XZ magic header.
- Dependencies: liblzma, `writen()` from internal lib helpers, perf debug logging.
- Integration role: lets perf transparently inflate compressed artifacts into file descriptors.
- Risks:
  - All writes are blocking and fully materialized; no partial-output recovery on failure.
  - Magic-byte detection only recognizes XZ framing, not arbitrary LZMA encodings.
- Study notes: the code is straight streaming I/O; focus on `action` switching to `LZMA_FINISH` at EOF and on the explicit buffer flush when `avail_out == 0` or stream end.
