# Research: sources/bpf-next/tools/testing/selftests/filesystems/fuse/fuse_mnt.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/fuse/fuse_mnt.c`
Purpose: simple in-memory FUSE filesystem used by `fusectl_test`; it exposes a single read-write file `/test`.

Important symbols/configuration: global `content`/`content_size`, path constant `test_path`, handlers `test_getattr`, `test_readdir`, `test_open`, `test_read`, `test_write`, `test_truncate`, and `struct fuse_operations memfd_ops`. `main()` is just `fuse_main()`.

Dependencies/integration: libfuse API version 26 and standard file-operation callbacks. It exists only to provide a controllable FUSE mount for control-filesystem testing.

Risks/study notes: `test_write()` updates `content_size` before checking whether `realloc()` returned `NULL`, so OOM can leave inconsistent global state. `offset > content_size` returns `-EINVAL`, making sparse writes unsupported by design.
