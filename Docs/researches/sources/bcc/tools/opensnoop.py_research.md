# Research: sources/bcc/tools/opensnoop.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/opensnoop.py`
Purpose: full modern open-tracing tool supporting PID/TID/UID/name/container/flag filters, optional full relative-path reconstruction, ring buffer output, and `--exec`. Important symbols/config: `ArgString`, `filter_by_containers`, `run_cmd/cmd_ready/cmd_exited`, ringbuf `events`, dual implementations for kfunc vs kprobe, syscall variants `open/openat/openat2`, optional `FULLPATH`, and buffer sizing via `-b`. Dependencies/integration: runtime detects syscall prefixes, `openat2` presence, and kfunc availability; integrates with BCC ring buffer and exec helper to trace spawned commands. Risks/study notes: code generation is extensive, so filter placeholders must stay synchronized across kprobe/kfunc variants; full-path reconstruction walks `task->fs->pwd` and mount ancestry and is inherently kernel-layout-sensitive; `--exec` and `-p` are mutually exclusive by design.
