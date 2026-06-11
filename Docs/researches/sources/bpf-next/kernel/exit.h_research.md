# Research: sources/bpf-next/kernel/exit.h

Source group: `group-003913-446f8c38920b`
Grouped report: `Docs/researches/groups/group-003913-446f8c38920b_research.md`

## `sources/bpf-next/kernel/exit.h`
Purpose: local declarations for the wait/exit code.

Important symbols/configuration:
- `struct waitid_info`: compact kernel-side result carrier for `waitid`.
- `struct wait_opts`: shared state for wait operations, including target selector, output buffers, waitqueue entry, and transient error/status fields.
- Declares `pid_child_should_wake()`, `__do_wait()`, and `kernel_waitid_prepare()`.

Dependencies/integration:
- Included by `exit.c`; it defines the internal contract between syscall/front-end setup and the shared wait engine.

Risks:
- Minimal header, but `wait_opts` field semantics are subtle because callers rely on `notask_error`, `wo_stat`, and the embedded waitqueue entry being initialized exactly right.

Study notes:
- Useful as a map before reading the wait logic in `exit.c`; it shows the internal state threaded through the various wait helpers.
