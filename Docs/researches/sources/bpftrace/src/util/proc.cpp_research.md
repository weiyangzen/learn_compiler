# Research: sources/bpftrace/src/util/proc.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/proc.cpp`
Implements process abstractions over pidfds plus child-process spawning/control: `create_proc`, `create_child`, clone-based child bootstrap, exec/error handshake pipes, ptrace stop-at-exec mode, optional run-until-entry breakpointing on x86_64, wait/terminate/resume logic, and exit-status tracking. Depends on `FD`, `paths`, `strings`, ptrace/pidfd/clone syscalls, and `Result`. Integration role: supports features that need managed child processes, especially uprobe-related workflows. Risks: command parsing is a naive space split with no shell quoting semantics, `run_until_entry()` is x86_64-only and mutates process text with breakpoints, and several error paths rely on subtle parent/child pipe/ptrace sequencing.
