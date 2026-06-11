# Research: sources/bpf-next/fs/kernel_read_file.c

Source group: `group-003602-6993169d1528`
Grouped report: `Docs/researches/groups/group-003602-6993169d1528_research.md`

## `sources/bpf-next/fs/kernel_read_file.c`
Purpose: generic helper to read a regular file into kernel memory, with LSM checks and wrappers for path, init namespace path, and fd.

Important symbols/configuration: `kernel_read_file()` enforces `S_ISREG`, `deny_write_access()`, positive size bounded by `SSIZE_MAX`, optional whole-file allocation with `vmalloc()`, `security_kernel_read_file()` pre-check and `security_kernel_post_read_file()` post-check, and the partial-read contract around `offset`, `buf`, and `file_size`. Wrapper APIs are `kernel_read_file_from_path()`, `_initns()`, and `_from_fd()`.

Dependencies/integration: uses VFS opens, `kernel_read()`, LSM hooks, and init task root lookup for the init-namespace path variant.

Risks: partial reads are explicitly racy if the file changes between calls. Whole-file validation only happens when the entire file is read in one call. Memory ownership is asymmetric: the helper frees only buffers it allocated itself on failure.

Study notes: the whole-file vs chunked-read split is the key behavior distinction.
