# Research: sources/bpf-next/samples/pidfd/pidfd-metadata.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/pidfd/pidfd-metadata.c`
- Purpose: sample showing how a pidfd can stabilize access to `/proc/<pid>` metadata and validate that the PID has not been recycled.
- Key symbols: `pidfd_clone()` uses `clone(..., CLONE_PIDFD, ..., pidfd)`; `sys_pidfd_send_signal()` wraps the syscall; `pidfd_metadata_fd()` opens `/proc/<pid>` and then probes liveness with signal `0` via pidfd before using `openat(procfd, "status", ...)`.
- Dependencies/integration: depends on pidfd support, clone semantics, and `/proc` layout.
- Risks/study notes: stack allocation for `clone()` is tiny and local-array-based, acceptable for the trivial child but not generalizable; sample closes the pidfd once `/proc` validation is complete, so it demonstrates the pattern rather than long-term pidfd ownership.
