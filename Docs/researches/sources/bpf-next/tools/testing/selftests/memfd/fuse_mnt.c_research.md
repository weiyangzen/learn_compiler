# Research: sources/bpf-next/tools/testing/selftests/memfd/fuse_mnt.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/memfd/fuse_mnt.c`
Purpose: tiny FUSE filesystem exporting one delayed read-only file `/memfd` for GUP/race testing.

Important symbols/configuration: `memfd_content`, `memfd_path`; FUSE ops `getattr`, `readdir`, `open`, `read`; `fi->direct_io = 1`; `sleep(1)` in every read.

Dependencies: FUSE 2.6 API.

Integration role: creates a deterministic direct-IO read source that pins destination pages long enough for sealing race tests.

Risks: intentionally slow and single-file; any FUSE API/version drift would break it.

Study notes: the one-second read delay is the core mechanism enabling `get_user_pages()` race windows in `fuse_test.c`.
