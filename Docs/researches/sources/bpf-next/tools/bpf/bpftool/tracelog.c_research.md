# Research: sources/bpf-next/tools/bpf/bpftool/tracelog.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/bpftool/tracelog.c`
- Purpose: `bpftool tracelog` implementation for streaming `trace_pipe`.
- Important symbols: `get_tracefs_pipe()`, `validate_tracefs_mnt()`, `exit_tracelog()`, `do_tracelog()`, globals `trace_pipe_fd` and `buff`.
- Dependencies/integration: uses tracefs mount discovery, optional auto-mount via `mount_tracefs()`, JSON writer support, and signal handlers for clean shutdown.
- Risks/study notes: infinite read loop is intentionally blocking and signal-driven. Mount discovery is pragmatic rather than exhaustive; failure modes depend on tracefs permissions, mounting policy, and whether `block_mount` forbids automatic mounting.
