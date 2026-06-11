# Research: sources/bpf-next/include/trace/syscall.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/syscall.h`
- Purpose: common syscall-tracing metadata definitions and syscall tracepoint task-state propagation helper.
- Important symbols/config: `struct syscall_metadata` captures syscall name/number, arg descriptors, user-read semantics, and associated enter/exit events; `syscall_tracepoint_update()` mirrors `SYSCALL_TRACEPOINT` task work when syscall tracepoints are supported.
- Dependencies/integration: depends on tracepoint, unistd, trace-events, thread-info, and arch ptrace definitions; central to generated syscall enter/exit event plumbing.
- Risks/study notes: `user_arg_is_str`, `user_arg_size`, and `user_mask` indicate special userspace memory handling and are the key fields for ABI-sensitive syscall argument decoding.
