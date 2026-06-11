# Research: sources/bpf-next/tools/include/nolibc/sys/ptrace.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/ptrace.h`
- Purpose: NOLIBC wrapper for `ptrace(2)`.
- Important symbols: `_sys_ptrace(int op, pid_t pid, void *addr, void *data)`, public `ptrace(...)`.
- Dependencies: `../sys.h` for syscall plumbing; `<linux/ptrace.h>` for request constants.
- Integration role: direct syscall exposure for tracing/debug control in minimal userspace tools.
- Risks/study notes: public return type is `ssize_t` while raw helper returns `long`; callers must understand ptrace request-specific pointer semantics.
