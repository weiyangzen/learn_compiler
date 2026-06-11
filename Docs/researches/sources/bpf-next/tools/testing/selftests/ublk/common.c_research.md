# Research: sources/bpf-next/tools/testing/selftests/ublk/common.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/common.c`
Purpose: shared backing-file open/close logic for targets that emulate storage with files or block devices. Important symbols: `backing_file_tgt_init()` opens each configured path, optionally with `O_DIRECT`, and records sizes via `fstat` or `BLKGETSIZE64`; `backing_file_tgt_deinit()` fsyncs/closes registered backing fds. Dependencies/integration: used by `loop` and `stripe` targets through `kublk.h`. Risks/study notes: on some error branches it returns without closing all earlier opened files, so callers depend on higher-level teardown to avoid leaks.
