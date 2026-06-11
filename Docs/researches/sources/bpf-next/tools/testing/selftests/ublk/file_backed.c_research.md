# Research: sources/bpf-next/tools/testing/selftests/ublk/file_backed.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/file_backed.c`
Purpose: implements the `loop` target, translating ublk read/write/flush requests into io_uring operations on backing files, with support for zero-copy, auto buffer registration, shared-memory zero-copy, user-copy mode, and integrity metadata I/O. Important symbols: `ublk_to_uring_op()`, `loop_queue_tgt_rw_io()`, `loop_queue_shmem_zc_io()`, `ublk_loop_io_done()`, `ublk_loop_tgt_init()`, and `ublk_loop_memset_file()` for initializing PI metadata. Dependencies/integration: uses `backing_file_tgt_init()`, shared-memory globals from `kublk.c`, and integrity helpers from `kublk.h`; this is the main realistic storage backend in the suite. Risks/study notes: multiple I/O modes share the same completion path, so `user_data` packing and `tgt_ios` accounting are critical; integrity mode assumes the second backing file sizing convention is correct.
