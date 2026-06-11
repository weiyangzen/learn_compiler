# Research: sources/bpf-next/kernel/trace/trace_syscalls.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/trace/trace_syscalls.c`
- Purpose: implements ftrace/perf syscall entry/exit events, metadata lookup by syscall number, event field/print format generation, and optional faulting-in of user memory for selected syscall arguments.
- Important symbols: `syscalls_metadata`/`syscalls_metadata_sparse` map nr→`struct syscall_metadata`; `check_faultable_syscall()` annotates which syscall args are copied from userspace; `ftrace_syscall_enter()`/`ftrace_syscall_exit()` emit ring-buffer events; `perf_syscall_enter()`/`perf_syscall_exit()` do the perf/BPF path under `CONFIG_PERF_EVENTS`.
- Dependencies/config: relies on linker ranges `__start_syscalls_metadata`..`__stop_syscalls_metadata`, arch hooks like `arch_syscall_addr()` and compat filtering, `CONFIG_HAVE_SPARSE_SYSCALL_NR`, and trace/perf infrastructure. `TRACE_ITER(VERBOSE)` changes printing behavior; special handling exists for `__NR_openat`.
- Integration role: binds syscall metadata to trace event classes (`event_class_syscall_enter/exit`), registers/unregisters global syscall tracepoints on first/last consumer, and populates dynamic event payloads so tracefs/perf/BPF can consume consistent syscall records.
- Risks: user memory capture is bounded but still subtle; size/offset packing into 16-bit fields in `syscall_put_data()` is easy to misuse; sparse/non-sparse nr mapping must stay aligned with arch syscall tables; enable/disable refcounting and global `syscall_buffer` lifetime are concurrency-sensitive.
- Study notes: follow the flow `init_ftrace_syscalls()` → `init_syscall_trace()` → `reg_event_syscall_*()` → `ftrace/perf handlers`; the user-string path centers on `sys_fault_user()`, `syscall_get_data()`, and `syscall_put_data()`.
