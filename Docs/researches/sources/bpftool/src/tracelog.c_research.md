# Research: sources/bpftool/src/tracelog.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/tracelog.c`
- Purpose: Implements continuous trace pipe streaming for `bpftool tracelog`.
- Important symbols/configuration: `get_tracefs_pipe()`, `validate_tracefs_mnt()`, global `trace_pipe_fd`/`buff`, and signal cleanup via `exit_tracelog()`.
- Dependencies/integration: Uses tracefs mount discovery/mounting helpers from `main.h`; shared by `prog.c` when delegating default tracelog behavior.
- Risks and study notes: Reads indefinitely until signal or error; JSON mode emits raw trace lines as strings; mount fallback depends on `block_mount` policy and can mutate system state.
