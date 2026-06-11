# Research: sources/bpf-next/security/landlock/task.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/task.c`
Purpose: enforces Landlock ptrace and IPC scoping rules. Important symbols: hierarchy relation helpers `domain_scope_le()`, `domain_ptrace()`, scope comparison `domain_is_scoped()`, UNIX helpers `sock_is_scoped()` and `is_abstract_socket()`, and hooks `hook_ptrace_access_check()`, `hook_ptrace_traceme()`, `hook_unix_stream_connect()`, `hook_unix_may_send()`, `hook_task_kill()`, `hook_file_send_sigiotask()`. Dependencies: task/cred/RCU/socket internals, `audit.h`, `cred.h`, `domain.h`, `fs.h`, `ruleset.h`. Integration role: covers non-filesystem isolation semantics: ptrace ancestry, abstract UNIX socket scoping, process signal scoping, and SIGIO ownership signaling. Risks/study notes: several same-thread-group exceptions intentionally weaken scope checks for thread semantics; audit attribution varies between ptrace hooks and is documented inline.
