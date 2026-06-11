# Research: sources/bcc/libbpf-tools/mountsnoop.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/mountsnoop.c`
- **Purpose:** User-facing decoder/printer for mount syscall tracing, including both compact and vertical output formats.
- **Important symbols/configuration:** CLI toggles PID filter, timestamp emission, detailed mode, and verbosity. Several static tables decode mount, `fsmount`, `fsconfig`, and `move_mount` flags. `gen_call()` renders a syscall-like string from `struct event`; `main()` conditionally disables newer syscall tracepoints if the running kernel lacks them.
- **Dependencies/integration/risks:** Depends on `mountsnoop.skel.h`, `compat.h`, `btf_helpers.h`, and `trace_helpers.h`. It uses the repo’s `bpf_buffer` abstraction rather than raw perf/ring APIs. Risks/study notes: some formatting helpers use static buffers and are not reentrant; `gen_call()`’s `MOVE_MOUNT` format appears mismatched with the syscall signature and the event schema does not store `flags` for `move_mount` in BPF before printing it, so displayed flags may be bogus or uninitialized.
