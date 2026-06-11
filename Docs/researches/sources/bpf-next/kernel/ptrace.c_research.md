# Research: sources/bpf-next/kernel/ptrace.c

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/ptrace.c`
Purpose: machine-independent core of ptrace attach/detach, access checks, signal/syscall-stop handling, regset operations, and syscall entry points for native and compat ABIs.

Important symbols/configuration: `ptrace_access_vm()`, `__ptrace_link()/__ptrace_unlink()`, `ptrace_check_attach()`, `__ptrace_may_access()`, `ptrace_attach()`, `ptrace_detach()`, `ptrace_resume()`, `ptrace_request()`, `SYSCALL_DEFINE4(ptrace)`, and `COMPAT_SYSCALL_DEFINE4(ptrace)`. Helpers for `PTRACE_GET/SET_SYSCALL_INFO`, `PTRACE_PEEKSIGINFO`, regsets, sigmasks, and seccomp/rseq/user-dispatch requests are included under config guards.

Dependencies: task list locking, sighand locking, LSM hook `security_ptrace_access_check()`, namespace capability checks, MM access helpers, audit, seccomp, regset APIs, and architecture hooks (`arch_ptrace`, syscall_get/set helpers).

Integration role: central coordinator between userspace ptrace requests, common Linux task state transitions, and architecture-specific register/syscall mechanics. It also enforces parent/tracer relationships and freeze semantics around traced tasks.

Risks: highly concurrency-sensitive around task state, signal delivery, and credential changes. Access-control logic is layered and subtle, especially with dumpability, namespace capabilities, and `PTRACE_MODE_*CREDS`. `ptrace_resume()` and attach/detach flows must preserve wait/stop semantics exactly or debuggers/userspace can see broken stop states.

Study notes: separate the file mentally into four areas: access permission checks, tracer/tracee linkage and stop-state control, request dispatch, and syscall/regset helpers. `ptrace_check_attach()` plus `ptrace_freeze_traced()` are key to understanding why later request handlers can safely inspect mutable tracee state.
