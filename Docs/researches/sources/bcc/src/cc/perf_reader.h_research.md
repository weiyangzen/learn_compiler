# Research: sources/bcc/src/cc/perf_reader.h

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/perf_reader.h`
- Purpose: C interface for the perf reader implementation.
- Important symbols: opaque `struct perf_reader`; creation, mmap, read, poll/consume, FD getter/setter APIs.
- Dependencies/config: imports callback types from `libbpf.h`; C/C++ compatible via `extern "C"`.
- Integration role: narrow ABI consumed by `libbpf.c` and FFI layers.
- Risks/study notes: opaque type keeps ABI stable, but all callers must honor ownership and mmap lifecycle implied by `perf_reader_free()`.
