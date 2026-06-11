# Research: sources/bpftrace/src/stdlib/include/linux/posix_types.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/include/linux/posix_types.h`
Purpose: minimal Linux POSIX/UAPI type layer. Important symbols: `__FD_SETSIZE`, `__kernel_fd_set`, `__kernel_sighandler_t`, `__kernel_key_t`, and `__kernel_mqd_t`. Dependencies: `<linux/stddef.h>` plus architecture-specific `<asm/posix_types.h>`. Integration role: provides base kernel-flavored POSIX types for other vendored Linux headers in the stdlib include tree. Risks/study notes: correctness depends on the matching `asm` header set; `__FD_SETSIZE` is hard-coded to 1024 and the file intentionally overrides any previous `__FD_SETSIZE`.
