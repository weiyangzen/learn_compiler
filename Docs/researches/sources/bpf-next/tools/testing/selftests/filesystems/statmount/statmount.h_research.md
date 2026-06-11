# Research: sources/bpf-next/tools/testing/selftests/filesystems/statmount/statmount.h

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/statmount/statmount.h`
Purpose: userspace wrapper/header for `statmount` and `listmount` syscalls plus allocation helpers.

Important symbols/configuration: architecture-specific fallbacks for `__NR_statmount` and `__NR_listmount`; `statmount()` populates `struct mnt_id_req` differently for by-fd and by-id/ns queries; `statmount_alloc*()` auto-grow buffers on `EOVERFLOW`; default starting buffer is `STATMOUNT_BUFSIZE` (`32 KiB`).

Dependencies: kernel UAPI from `<linux/mount.h>`, raw `syscall()` ABI.

Integration role: shared ABI adapter for multiple selftests, especially around mount namespace ID and variable-length string payloads.

Risks: buffer growth is unbounded except by allocation failure; callers must free returned buffers. Assumes kernel `struct mnt_id_req` versioning matches included headers.

Study notes: important file for understanding `STATMOUNT_BY_FD` vs id/ns queries and why many tests use `statmount_alloc()` instead of stack structs.
