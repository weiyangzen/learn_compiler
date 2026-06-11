# Research: sources/bpf-next/tools/testing/selftests/mincore/mincore_selftest.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/mincore/mincore_selftest.c`
Purpose: kselftest suite for `mincore()` API errors and residency behavior on anonymous, hugepage, file-backed, and tmpfs mappings.

Important symbols/configuration: `FILE_SIZE` 4 MiB; tests `basic_interface`, `check_anonymous_locked_pages`, `check_huge_pages`, `check_file_mmap`, `check_tmpfs_mmap`; uses `O_TMPFILE`, `fallocate`, `madvise(MADV_DONTNEED)`.

Dependencies: `mincore`, `mlock/munlock`, hugepage support, tmpfs `/dev/shm`, kselftest harness.

Integration role: validates both documented userspace API behavior and practical residency semantics including readahead observation.

Risks: readahead assertions are intentionally loose but still depend on environment; hugepage test skips on `ENOMEM`/`EINVAL`; file-backed test depends on filesystem support for `O_TMPFILE` and `fallocate`.

Study notes: vector semantics are treated as exact `0/1` values, which is fine here because only low bit matters and test uses freshly zeroed buffers.
